# Day 3: Fixing the 2-hour time offset on DC01

**Date:** 2026-12-11 (fix made on 2026-12-09)

**Lab:** DC01 (Windows Server domain controller, terrylab.local), Wazuh 4.14 server (OVA), Windows 11 host laptop

## The problem
On Day 2, every Wazuh alert was exactly 2 hours later than the same event in DC01's Event Viewer (DC01 6:08:15 PM = Wazuh 20:08:15). DC01's taskbar clock was also 2 hours behind my laptop's. Matching events across tools meant converting every timestamp by hand, which is slow and easy to get wrong during an investigation.

## What I did
1. Checked the laptop's time zone: Central Time (UTC-06:00).
2. On DC01, in PowerShell as administrator, checked the time zone and clock:

   ```powershell
   Get-TimeZone; Get-Date
   ```

   DC01 was set to a time zone 2 hours behind Central, while its clock itself was correct.
3. Changed it to match the laptop:

   ```powershell
   Set-TimeZone -Id "Central Standard Time"
   ```

4. Confirmed DC01's clock now matches the laptop's, and checked again two days later: it still shows the correct time.

## Why the clock looked wrong but wasn't
Windows records event times in UTC and only converts them for display. DC01's clock was correct; it was just displaying in the wrong time zone. Changing the zone didn't change any events, only how they're shown. The Day 1 failed logons should now display at 8:08 PM in Event Viewer instead of 6:08 PM, the same time Wazuh shows.

## My conclusion
- The 2-hour gap was a display problem (wrong time zone), not a clock that was off.
- After the fix, DC01, Wazuh and the laptop all show the same time, so events can be matched across tools without converting.
- The Day 1 and Day 2 entries still use DC01's old times (6:08 PM). Their events happened at 8:08 PM Central.

## What I learned
- When two tools disagree by a whole number of hours, suspect a time zone setting before a broken clock
- Windows stores event times in UTC; the time zone only changes how they're displayed
- `Get-TimeZone` / `Set-TimeZone` check and change the time zone from PowerShell
- Time alignment across every system is a basic requirement for a SIEM: a timeline built from mismatched clocks can put events in the wrong order
