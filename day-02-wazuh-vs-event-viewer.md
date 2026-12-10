# Day 2: Wazuh vs Event Viewer (the Day 1 failed logons)

**Date:** 2026-12-09 (events reviewed are from 2026-11-22)

**Lab:** DC01 (Windows Server domain controller, terrylab.local) with a Wazuh agent, reporting to a Wazuh 4.14 server (OVA)

## What I did
Opened the Wazuh dashboard > Threat Hunting > Events, set the time range to Nov 22–23, 2026, and searched for the same failed logons I found by hand on Day 1:

```
data.win.system.eventID: 4625
```

Then searched for the account lockout and the successful logon that followed.

## What I found
- Wazuh received all 8 failed logons from agent DC01, the same 8 I counted in Event Viewer
- All 8 were against the account **testuser** (targetUserName), logon type 2. On Day 1 I wrote "administrator" as the account that failed. That was wrong: TERRYLAB\Administrator is the Subject, the session that made the attempts, and testuser is the account being guessed.
- 7 were alerted as rule 60122, level 5: "Logon Failure - Unknown user or bad password"
- The failure at 20:10:57 was raised to rule 60205, level 10: "Multiple Windows audit failure events". This is a correlation rule: one failure is low severity, but several in a short time become one higher-severity alert.
- Event 4740 (account locked out) at 20:10:57 was alerted as rule 60115, level 9: "User account locked out (multiple login errors)". The 7th wrong password locked the account, and Wazuh raised the brute force alert (60205) and the lockout alert (60115) at the same moment.
- The 8th failure (20:11:02), which Event Viewer labeled Account Lockout, was an attempt against the already-locked account. Wazuh treated it as an ordinary 60122 level 5 failure.
- 31 successful logons (4624) in the range, all rule 60106, level 3: "Windows Logon Success". Adding the targetUserName and logonType columns showed that the ones during and after the attack (20:09:46 to 20:12:47) are all DC01$ with logon type 3: the domain controller's own computer account connecting over the network, which Windows does in the background all the time. Searching `data.win.system.eventID: 4624 and not data.win.eventdata.targetUserName: DC01$` returned no results, so all 31 were DC01$.
- The 4624 at 6:11:46 PM that I flagged on Day 1 is one of these DC01$ logons, not the attacker getting in
- Every Wazuh timestamp is exactly 2 hours after DC01's (DC01 6:08:15 PM = Wazuh 20:08:15) because DC01's clock/time zone doesn't match the rest of the lab

## Event Viewer vs Wazuh

| | Event Viewer (Day 1) | Wazuh (Day 2) |
|---|---|---|
| Failed logons | 8 × 4625 | 8 alerts |
| Target account | I misread it as administrator (the Subject) | testuser, shown in its own targetUserName column |
| Severity | None, every event looks the same | Level 5 each, level 10 for the burst |
| Brute force pattern | I had to spot it myself | Flagged automatically by rule 60205 |
| Account lockout | Task Category "Account Lockout" on the 8th 4625 | Separate alert from event 4740: rule 60115, level 9 |
| Successful logon after the attack | A 4624 at 6:11:46 PM that looked suspicious | Same event: DC01$ (computer account), type 3, so not the attacker |
| Time of first failure | 6:08:15 PM | 20:08:15 |

## My conclusion
- Wazuh detected the attack correctly: 8 failed logons, a level 10 brute force alert (60205) and a level 9 lockout alert (60115), all within the same second the account locked.
- The password guessing against testuser failed. The account locked after the 7th attempt, and every successful logon in the two-day window was DC01$, the server's own computer account.
- This corrects two things in my Day 1 write-up: the targeted account was testuser, not administrator, and the 4624 that followed the failures was normal background activity, not the attacker getting in. A failure burst followed by a success only means compromise if the success is for the same account.

## Screenshots
![Wazuh 4625 alerts](screenshots/day-02-wazuh-4625.png)

![Wazuh 4624 logons with account name and logon type](screenshots/day-02-wazuh-4624.png)

## What I learned
- A SIEM's value is correlation: rule 60205 turns several low-level failures into one level 10 alert an analyst will actually see
- Wazuh rule levels run 0–15; 12 and above is high or critical
- Check that clocks agree across systems before matching events by time
- On a domain controller the lockout has its own event, 4740. Searching only 4625 would have missed it, so search for every event ID that's part of the story.
- In a 4625, the Subject is who made the attempt and "Account For Which Logon Failed" (targetUserName in Wazuh) is the account being attacked. Don't mix them up.
- Accounts ending in `$` are computer accounts. DC01$ logging on with type 3 is normal domain controller noise, not a person.
- Add columns (via "available fields") instead of opening events one by one: targetUserName and logonType answered the question for 15 events at once
