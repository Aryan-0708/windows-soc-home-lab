# Cross-source process-creation validation

This supplemental query compares Windows Security Event ID 4688 with Sysmon Event ID 1 for the controlled marker `SOC-CHAIN-TEST-20261126`. It normalizes the hexadecimal PID representations in Security 4688 to decimal, groups records by normalized process ID, and checks whether both telemetry sources corroborate the process and parent-PID context.

The query also extracts Sysmon ProcessGuid and ParentProcessGuid values for analyst review. Its grouping key is normalized PID; it does not perform the GUID-based lineage join used by the separate Case 03 PowerShell → CMD → PowerShell detection. Keep these two correlation approaches distinct.

The documented lab result was four corroborated process instances: PIDs 5460, 1972, 2644 and 784. This validation is limited to the controlled test data and does not establish production performance.
