# Screenshot evidence pack — Project 1

Six sanitized image files are included. The images are genuine Splunk screenshots supplied in the conversation; only sensitive fields have been covered with opaque redaction blocks. Detection names, event counts, process names/PIDs, ports and detection outcomes were retained where useful.

## Files

- `01-soc-overview-dashboard.png` — four-panel dashboard overview.
- `02-repeated-network-logon-failures.png` — Case 01 result; test account and source IP masked.
- `03-powershell-encoded-command.png` — Case 02 result; process GUID and endpoint identity masked.
- `04-powershell-cmd-powershell-chain.png` — Case 03 result; original PowerShell GUID masked.
- `04b-process-chain-right-side.png` — companion Case 03 horizontal-scroll view; GUIDs and endpoint username masked.
- `05-blocked-tcp-multi-port-reconnaissance.png` — Case 04 result; source/destination IPs masked.

These images are sanitized evidence only. Keep the original unredacted screenshots private. Review them again before placing them in a public repository.

Public screenshot cleanup: absolute Windows system paths were replaced with executable basenames (for example, `powershell.exe`, `cmd.exe`, and `svchost.exe`). Detection names, process IDs, timestamps, port values, threshold counts, and benign lab markers were retained where useful.
