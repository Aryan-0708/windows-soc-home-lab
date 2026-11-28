# Splunk detection templates

This folder contains four public, generalized SPL reference templates, one per case. The queries are not byte-for-byte exports from the live Splunk instance. Case 01 and Case 04 reproduce the generalized SPL printed in the latest sanitized reports. Case 02 is identified by its report as a sanitized reconstruction. Case 03 is reconstructed from the documented join-style ProcessGuid / ParentProcessGuid logic because the report describes the implementation but does not print the complete query.

| File | Saved report | Evidence / behavior |
|---|---|---|
| [`Case01.spl`](Case01.spl) | SOC - Repeated Network Logon Failures | Event 4625, Logon Type 3, bad-password SubStatus `0xC000006A`, same source/account, rolling five-minute count of at least five. |
| [`Case02.spl`](Case02.spl) | SOC - PowerShell Encoded Command Execution | Sysmon Event 1; PowerShell / pwsh with `-enc` or `-EncodedCommand`. Encoded payload is omitted from the output table. The short alias was not separately tested. |
| [`Case03.spl`](Case03.spl) | SOC - PowerShell CMD PowerShell Process Chain | Join-style GUID lineage: PowerShell parent → CMD → child PowerShell within five minutes. This is a documented-logic reconstruction, not the original saved query export. |
| [`Case04.spl`](Case04.spl) | SOC - Blocked TCP Multi-Port Reconnaissance | Event 5157, TCP, one source/destination pair, at least three distinct destination ports in a rolling five-minute window. |

## Before reuse

1. Confirm the Splunk index, source, host constraint, and XML extraction fields for your event inputs.
2. Replace `<TARGET_WINDOWS_ENDPOINT>` in Case 04 with an authorized endpoint value, or remove the host filter only when the broader search is appropriately scoped.
3. Add a private host filter to Case 01 before deployment; the public template omits the lab host value.
4. Validate each query against raw authorized events and compare it with the corresponding case report.
5. Case 03 uses a join-style search and is intended for the small lab data volume documented in the case report; review subsearch/join limits before production use.
6. Splunk Free in this lab provided saved reports and manual dashboard investigation views, not native scheduled notifications.

The separate cross-source correlation validation is [`../validation/cross-source-correlation.spl`](../validation/cross-source-correlation.spl); it should not be confused with the process-chain analytic in Case 03.
