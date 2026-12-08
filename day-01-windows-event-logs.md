# Day 1: Windows Event Logs (4624 and 4625)

**Date:** 2026-12-08
**Lab:** DC01 (Windows Server domain controller) with Wazuh

## What I did
Opened Event Viewer > Windows Logs > Security and filtered for 4624 and 4625.

## What I found
- Seven 4625 (failed logon) events within about 3 minutes
- A 4624 (successful logon) about 40 seconds after the last failure
- Account name:
- Source address:
- Logon type:
- Failure reason:

## My conclusion
(Three lines: what happened, whether it looks like an attack, and why.)

## Screenshot
![Security log](screenshots/day-01-security-log.png)

## What I learned
- 4625 = failed logon, 4624 = successful logon
- A run of failures followed by a success is a classic brute force pattern
