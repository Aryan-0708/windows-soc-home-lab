# Case 02 — PowerShell Encoded Command Execution

**Saved report:** `SOC - PowerShell Encoded Command Execution`  
**Outcome:** Detection passed for an authorized benign test.  
**ATT&CK:** [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) and [T1027.010 — Command Obfuscation](https://attack.mitre.org/techniques/T1027/010/) (behavior mappings only).

## Objective

Identify PowerShell process creation where the command line includes the `-enc` or `-EncodedCommand` switch, then investigate the process and script-block context.

## Controlled scenario and evidence

A benign PowerShell script string was encoded as Base64 using Unicode/UTF-16LE encoding and passed to a child `powershell.exe` process with `-NoProfile -EncodedCommand`. The decoded script wrote the marker `SOC-PS-ENCODED-TEST-20261127` and ran `Get-Date`.

Evidence included Sysmon Event ID 1, Security Event ID 4688, PowerShell Event ID 4104 and the saved Splunk report. The Sysmon child PID was 3112; Security 4688 represented its NewProcessId as hexadecimal `0xC28`, which converts to decimal 3112. Event 4104 recorded the wrapper and decoded script block.

## Detection and result

The saved report matched one PowerShell process with an encoded-command switch and showed parent-process context. Reference search: [`Case02.spl`](../detections/Case02.spl).

## Analyst assessment

T1059.001 is supported because PowerShell executed. T1027.010 is supported as an encoding/obfuscation behavior because the command was passed in Base64 form. The known decoded content was benign. Encoded-command use alone does not prove malicious intent or evasion. No malicious payload, persistence, credential access, lateral movement, or compromise was established.

## Follow-up and limitations

- A console `Get-Date` value and SIEM event timestamps differed by approximately 13 hours 30 minutes. The discrepancy remains unresolved; validate endpoint clock/time zone and Splunk rendering before normalizing the timeline.
- The detection includes the abbreviated `-enc` switch, but that alias was not separately tested.
- T1027.013 Encrypted/Encoded File is not mapped because no encoded file was observed.
- Preserve original raw command lines privately; mask full Base64 arguments in public evidence.
