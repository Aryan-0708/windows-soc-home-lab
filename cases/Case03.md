# Case 03 — PowerShell → CMD → PowerShell Process Chain

**Saved report:** `SOC - PowerShell CMD PowerShell Process Chain`  
**Outcome:** Detection passed for two authorized benign branches.  
**ATT&CK:** [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) and [T1059.003 — Windows Command Shell](https://attack.mitre.org/techniques/T1059/003/) (interpreter behavior mappings only).

## Objective

Identify an existing PowerShell process launching `cmd.exe`, which then launches a child PowerShell process within the configured five-minute sequence window.

## Controlled scenario and evidence

The benign marker `SOC-CHAIN-TEST-20261126` was written using a process sequence initiated from an existing interactive PowerShell session. Two branches were recorded:

| Branch | Process sequence | CMD-to-child PowerShell interval |
|---|---|---:|
| A | PowerShell PID 7096 → CMD PID 5460 → PowerShell PID 1972 | about 68 ms |
| B | PowerShell PID 7096 → CMD PID 2644 → PowerShell PID 784 | about 25 ms |

The chain detection returned two rows and used Sysmon Event ID 1 ProcessGuid / ParentProcessGuid relationships to connect CMD to its child PowerShell process.

A separate cross-source validation compared Sysmon Event ID 1 with Windows Security Event ID 4688. It normalized the Security hexadecimal PIDs and corroborated four process instances: 5460, 1972, 2644 and 784. All four source groups were `Corroborated`, and all parent-PID checks were `Consistent`.

Reference searches: [`Case03.spl`](../detections/Case03.spl) and [`cross-source-correlation.spl`](../validation/cross-source-correlation.spl).

## Important correlation distinction

The supplemental cross-source query groups Security 4688 and Sysmon Event 1 records by normalized PID/parent PID; it extracts and displays GUID values but does not group by GUID. The Case 03 process-chain detection uses ProcessGuid / ParentProcessGuid lineage. These are distinct validation steps and must not be conflated.

## Analyst assessment

The process tree supports PowerShell and Windows Command Shell interpreter behavior. The child command wrote a benign marker. No malicious command execution, payload, persistence, privilege escalation, lateral movement, C2, or compromise was established.

## Follow-up and limitations

- PID reuse is possible. Use host and bounded time context; prefer ProcessGuid / ParentProcessGuid for process-instance lineage.
- The two branches came from one controlled endpoint test; production precision and false-positive performance were not measured.
- Epoch timestamps in the dashboard/report could be rendered as readable dates for analyst usability.
