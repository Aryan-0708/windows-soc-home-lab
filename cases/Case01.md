# Case 01 — Repeated Network Logon Failures

**Saved report:** `SOC - Repeated Network Logon Failures`  
**Outcome:** Detection passed for an authorized lab test.  
**ATT&CK:** [T1110.001 — Password Guessing](https://attack.mitre.org/techniques/T1110/001/) (controlled behavior mapping only).

## Objective

Detect repeated incorrect-password network logons from the same source against the same target account within a rolling five-minute window.

## Controlled scenario and evidence

Five manually issued SMB authentication attempts used an incorrect password against one dedicated standard local test account. The client-side `smbclient` attempts returned `NT_STATUS_LOGON_FAILURE`. Windows Security Event ID 4625 recorded the failed logons with Logon Type 3, Status `0xC000006D`, and SubStatus `0xC000006A` (bad password).

## Detection and result

The saved SPL filters Event 4625 to Logon Type 3 and SubStatus `0xC000006A`, groups by source address and target account, and applies `streamstats time_window=5m`. The five attempts occurred within 4 minutes 51.911 seconds. The report produced one summarized row with `max_failures=5`.

Reference search: [`Case01.spl`](../detections/Case01.spl). Detailed report: [`Case01-Repeated-Network-Logon-Failures.pdf`](../docs/case-reports/Case01-Repeated-Network-Logon-Failures.pdf).

## Analyst assessment

The event sequence is consistent with password guessing behavior, and T1110.001 is used only as a controlled simulation mapping. One source and one account were involved. No successful logon, account lockout, lateral movement, remote command execution, data access, or real adversary attribution was established.

## Follow-up and limitations

- Confirm the temporary inbound SMB firewall allow rule used for the test has been removed or disabled. Cleanup status was not confirmed in the reviewed evidence.
- T1110.003 Password Spraying is not mapped because only one account was targeted.
- T1078 Valid Accounts is not mapped because no successful logon was shown.
- Validate the detection against additional benign authentication baselines before operational use.
