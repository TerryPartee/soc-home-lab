# SOC Home Lab

A daily journal of my home lab work: a Windows Server domain controller (DC01) monitored with Wazuh, used to practice log analysis and detection.

## Days

| Day | Topic |
|-----|-------|
| [Day 1](day-01-windows-event-logs.md) | Windows Event Logs: 4624 and 4625 (failed logons followed by a success) |
| [Day 2](day-02-wazuh-vs-event-viewer.md) | Wazuh vs Event Viewer: how a SIEM alerted on the same failed logons |
| [Day 3](day-03-dc01-time-zone.md) | Fixing a 2-hour time offset between DC01 and Wazuh (time zone, not clock) |
| [Day 4](day-04-linux-failed-logins.md) | Failed logins on Linux: SSH and console failures on the Wazuh server, compared to Windows |
