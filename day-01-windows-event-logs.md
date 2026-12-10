# Day 1: Windows Event Logs (4624 and 4625)

**Date:** 2026-12-08 (events reviewed are from 2026-11-22)

**Lab:** DC01 (Windows Server domain controller, terrylab.local) with Wazuh

## What I did
Simulated failed logins on DC01 at the console, then opened Event Viewer > Windows Logs > Security and reviewed the 4624 and 4625 events.

## What I found
- Eight 4625 (failed logon) events between 6:08:15 PM and 6:11:01 PM on 2026-11-22 (under 3 minutes)
- The last one (6:11:01 PM) is categorized as Account Lockout
- A 4624 (successful logon) at 6:11:46 PM, 45 seconds after the last failure
- Logon type: 2 (interactive, at the console)
- Subject (who initiated the attempts): TERRYLAB\Administrator
- Account that failed to log on: testuser (corrected on [Day 2](day-02-wazuh-vs-event-viewer.md); I first wrote administrator, which is the Subject)
- Failure reason: Unknown user name or bad password (Status 0xC000006D, Sub Status 0xC000006A = valid username, wrong password)
- Source network address: ::1 (IPv6 localhost), workstation DC01, so the attempts came from the server itself

## My conclusion
- Eight failed interactive logons (4625, logon type 2) occurred on DC01 in under 3 minutes and ended in an account lockout.
- This matches a local password-guessing attempt (simulated by me at the console), not a remote attack: logon type 2 and no remote source address.
- The account lockout policy worked as intended and stopped further guessing.

## Screenshot
![Security log](screenshots/day-01-security-log.png)

## What I learned
- 4625 = failed logon, 4624 = successful logon
- A burst of failures followed by a success is a classic brute force pattern, but you have to check that the 4624 is for the same account before calling it a compromise
- Logon type tells you where the attempt came from: 2 = at the keyboard, 3 = over the network, 10 = RDP
- Task Category "Account Lockout" on a 4625 means the lockout policy kicked in
