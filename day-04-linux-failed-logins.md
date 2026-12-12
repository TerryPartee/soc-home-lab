# Day 4: Failed logins on Linux (the Wazuh server)

**Date:** 2026-12-12

**Lab:** Wazuh 4.14 server (OVA, Amazon Linux 2023, 192.168.251.129), which also monitors itself as agent 000. Attempts made from my laptop (192.168.251.1).

## What I did
Made failed logins on purpose, the Linux version of Day 1:

- SSH from my laptop as a user that doesn't exist: `ssh fakeuser@192.168.251.129`, 3 wrong passwords
- SSH as the real account `wazuh-user`, one wrong password per connection, 3 connections
- Logins at the VM's own console as `wazuh-user`

Then searched for them in the Wazuh dashboard > Threat Hunting > Events, time range today:

```
agent.id: "000" and (rule.groups: authentication_failed or rule.groups: sshd or rule.groups: pam)
```

and added the columns rule.id, rule.level, data.srcip, data.srcport and data.srcuser.

## What I found
28 alerts, all level 4 to 10, between 15:18:54 and 15:32:22:

| Time | Rule | Level | What it was |
|---|---|---|---|
| 15:18:54–15:19:10 | 5710 sshd: Attempt to login using a non-existent user | 5 | The 3 `fakeuser` attempts, from 192.168.251.1, all on source port 49175 (one SSH connection) |
| 15:19:40–15:19:44 | 5760 sshd: authentication failed, 5503, 5557, then 5762 connection reset | 4–5 | Wrong password for wazuh-user over SSH, then I closed the connection (port 53678) |
| 15:20:04–15:20:56 | same set | 4–5 | Second SSH connection, one wrong password (port 53679) |
| 15:22:04–15:22:18 | same set | 4–5 | Third SSH connection, one wrong password (port 53684) |
| 15:25:52–15:26:47 | 5557 unix_chkpwd: Password check failed, 5503 PAM: User login failed, 2501 syslog: User authentication failure | 5 | Failed logins at the VM console, no source IP |
| 15:26:11 | 2502 syslog: User missed the password more than one time | **10** | Correlation alert for the repeated console failures |
| 15:32:20–15:32:22 | 5557, 5503, 2501 | 5 | One more console failure, after a reboot |

- A non-existent user and a wrong password for a real user get **different rules**: 5710 vs 5760. That's the same distinction Windows makes with Sub Status 0xC0000064 (no such user) vs 0xC000006A (wrong password).
- One wrong password creates several alerts, one from each layer that saw it: sshd (5760), PAM (5503), the password checker unix_chkpwd (5557) and syslog (2501).
- SSH alerts have a source IP and port (my laptop, 192.168.251.1). Console alerts have none, like the logon type 2 / `::1` local logons on Day 1. That's how to tell a network attempt from someone at the keyboard.
- Each new SSH connection uses a new source port, so the port groups the alerts by connection.
- Rule 2502 (level 10) fired for the repeated console failures, like rule 60205 did for the Windows failures on Day 2. The SSH failures didn't reach a level 10 rule because each connection only had one wrong password.

## Windows (Days 1–2) vs Linux (Day 4)

| | Windows (DC01) | Linux (Wazuh server) |
|---|---|---|
| Failed logon | Event 4625 → Wazuh rule 60122 | sshd 5760 / PAM 5503 / unix_chkpwd 5557 |
| User doesn't exist | 4625 with Sub Status 0xC0000064 | Rule 5710 |
| Wrong password, real user | 4625 with Sub Status 0xC000006A | Rule 5760 (SSH) or 5503 (console) |
| Repeated failures | Rule 60205, level 10 | Rule 2502, level 10 |
| Local vs network | Logon type 2 vs 3/10 | No source IP vs source IP |
| Lockout | Event 4740 → rule 60115 | faillock, cleared by a reboot |

## What went wrong (and the real lesson)
These "simulated" failures weren't all simulated. I couldn't log in as `wazuh-user` at all, even with the password I thought was right. The Wazuh server has two separate accounts:

- `admin` for the web dashboard, which I changed on Day 2
- `wazuh-user`, the Linux account for SSH and the console

I'd been typing the dashboard password into the Linux login. The OVA default (`wazuh`) didn't work either, even after a reboot cleared any faillock lockout, so the Linux password had been changed at some point and I no longer know it. Recovering it is a job for another day (booting the VM from a rescue ISO and resetting it).

## My conclusion
- Wazuh recorded every failed login on its own server: the non-existent user, the wrong passwords over SSH with my laptop's IP, and the console attempts with no IP.
- Nothing here was an attack. Every failure came from me, from 192.168.251.1 or the console, at the times I made them.
- The bigger finding is an operations one: I locked myself out of my own SIEM server by mixing up two accounts. In a real job this is a helpdesk ticket, and the fix is a password manager plus a documented recovery process.

## Screenshots
![Wazuh alerts for the failed Linux logins](screenshots/day-04-wazuh-linux-failures.png)

## What I learned
- In DQL, put IDs with leading zeros in quotes: `agent.id: 000` returned nothing, `agent.id: "000"` returned the server's alerts
- The Wazuh server monitors itself as agent 000
- Rule 5710 = SSH login with a user that doesn't exist; 5760 = SSH wrong password for a real user. A burst of 5710s with many different usernames is the classic sign of an internet SSH scan.
- On Linux one failed login is logged by several components (sshd, PAM, unix_chkpwd, syslog), so one attempt can be 3–4 alerts. Count by connection or by time, not by alert.
- The dashboard `admin` account and the Linux `wazuh-user` account are different accounts with different passwords. Keep track of which credential belongs to which.
