# Windows SOC Home Lab — Splunk SIEM & Detection Engineering

A controlled Windows SOC home lab demonstrating endpoint telemetry collection, Splunk detection engineering, process-chain investigation, cross-source event correlation, and evidence-based MITRE ATT&CK mapping.

> **Scope:** All four detection scenarios were authorized, controlled lab simulations using benign activity. A detection passing means the saved Splunk search returned the expected test evidence. It does **not** establish malicious activity, compromise, or adversary attribution.

## Project overview

The project follows an entry-level SOC investigation workflow:

1. Collect Windows endpoint and security telemetry with Sysmon, Windows Security auditing, and PowerShell Script Block Logging.
2. Forward selected event channels to Splunk Enterprise using the Splunk Universal Forwarder.
3. Normalize and correlate process evidence across Sysmon Event ID 1 and Windows Security Event ID 4688.
4. Build and validate four SPL detection searches.
5. Investigate each result, document confirmed facts and evidence limitations, and map only supported behavior to MITRE ATT&CK.
6. Present the architecture, generalized SPL templates, case reports, workbook, and sanitized screenshots in a GitHub-ready structure.

## Lab architecture

![Windows SOC Home Lab architecture](docs/architecture.png)

[Open the vector architecture diagram](docs/architecture.svg).

The architecture separates controlled test traffic from event forwarding. Kali Linux generated authorized lab activity toward a Windows endpoint VM. The endpoint collected Sysmon, Windows Security, and PowerShell telemetry; Splunk Universal Forwarder sent selected channels to Splunk Enterprise 10.4.2 on a separate SIEM workstation over TCP 9997. Architecture labels are role-based; private addresses and endpoint identifiers are not published.

## Telemetry sources

| Source | Event IDs | Project use |
|---|---|---|
| Sysmon | 1, 3, 22 | Process creation, network connections, DNS queries |
| Windows Security | 4624, 4625, 4688, 5157 | Successful/failed logons, process creation, WFP blocked connections |
| PowerShell Operational | 4104 | Script Block Logging and decoded script-content review |

## Detection catalogue

| Case | Saved Splunk report | Detection logic | Validated lab result | Detailed report |
|---|---|---|---|---|
| 01 | `SOC - Repeated Network Logon Failures` | Event 4625, Logon Type 3, bad-password SubStatus `0xC000006A`, same source/account, rolling 5-minute count ≥ 5 | Five failed attempts over 4m 51.911s; one summarized threshold row | [Case 01 PDF](docs/case-reports/Case01-Repeated-Network-Logon-Failures.pdf) · [SPL](detections/Case01.spl) |
| 02 | `SOC - PowerShell Encoded Command Execution` | Sysmon Event 1 for `powershell.exe` / `pwsh.exe` with an `-enc` or `-EncodedCommand` switch | One matching process; decoded test script was benign | [Case 02 PDF](docs/case-reports/Case02-PowerShell-Encoded-Command-Execution.pdf) · [SPL](detections/Case02.spl) |
| 03 | `SOC - PowerShell CMD PowerShell Process Chain` | PowerShell → CMD → child PowerShell, linked by ProcessGuid / ParentProcessGuid within a 5-minute sequence window | Two process-chain results; four process instances corroborated | [Case 03 PDF](docs/case-reports/Case03-PowerShell-CMD-PowerShell-Process-Chain.pdf) · [SPL](detections/Case03.spl) |
| 04 | `SOC - Blocked TCP Multi-Port Reconnaissance` | Event 5157 TCP blocks for one source/destination pair across at least three distinct ports in a rolling 5-minute window | Twelve blocked attempts across ports 135, 139, 445; eight qualifying event-level rows | [Case 04 PDF](docs/case-reports/Case04-Blocked-TCP-Multi-Port-Reconnaissance.pdf) · [SPL](detections/Case04.spl) |

The SPL files are **sanitized generalized reference templates**, not byte-for-byte exports from the live Splunk instance. Case 01 and Case 04 reproduce generalized query text from their sanitized reports. The Case 02 report explicitly calls its query a sanitized reconstruction. The Case 03 report documents join-style GUID correlation but does not print the full SPL; its file is a clearly labeled reference reconstruction of that documented logic. Review `detections/README.md` before reuse.

## SOC dashboard and visual evidence

The Splunk Dashboard Studio dashboard **Windows SOC Home Lab - SOC Overview** contains four titled detection panels. The screenshots are genuine captures from the supplied Splunk reports/dashboard; the public copies have been redacted. Original unredacted captures are not included.

### Four-panel SOC overview

![SOC overview dashboard](evidence/screenshots/01-soc-overview-dashboard.png)

### Case 01 — repeated network logon failures

![Repeated network logon failures](evidence/screenshots/02-repeated-network-logon-failures.png)

The report returned one summarized row at the five-failure threshold. Source and account identifiers are masked.

### Case 02 — encoded PowerShell command execution

![Encoded PowerShell detection](evidence/screenshots/03-powershell-encoded-command.png)

The view shows one matching PowerShell process and its detection context. Process GUID and endpoint-user values are redacted; the full encoded argument is not exposed.

### Case 03 — PowerShell → CMD → PowerShell process chain

![PowerShell process-chain detection](evidence/screenshots/04-powershell-cmd-powershell-chain.png)

![PowerShell process-chain details](evidence/screenshots/04b-process-chain-right-side.png)

The two branches show the parent/child interpreter sequence. The companion view retains process relationship evidence while masking unique identifiers and endpoint-user details.

### Case 04 — blocked TCP multi-port reconnaissance

![Blocked TCP multi-port reconnaissance](evidence/screenshots/05-blocked-tcp-multi-port-reconnaissance.png)

The result shows TCP ports 135, 139, and 445 and a rolling blocked-attempt count reaching 12. Source and destination IP values are masked.

Screenshots support the written reports; they do not replace SPL or validation steps. The supplemental PID/parent-PID cross-source validation query is provided separately in [validation/cross-source-correlation.spl](validation/cross-source-correlation.spl); it is distinct from the GUID-based Case 03 process-chain detection.

## Investigation documents

- [Master SOC Summary — PDF](docs/Master-SOC-Summary.pdf)
- [Master SOC Summary — editable DOCX](docs/Master-SOC-Summary.docx)
- [Reviewed MITRE ATT&CK Evidence Mapping Matrix](docs/MITRE-ATTACK-Matrix.xlsx)
- [Lab setup summary](docs/LAB-SETUP.md)
- [Supplemental cross-source validation notes](validation/README.md)
- [Screenshot and redaction guide](docs/SCREENSHOT-GUIDE.md)
- [Case 01 Markdown summary](cases/Case01.md)
- [Case 02 Markdown summary](cases/Case02.md)
- [Case 03 Markdown summary](cases/Case03.md)
- [Case 04 Markdown summary](cases/Case04.md)

## MITRE ATT&CK mapping

The reviewed workbook contains five unique Enterprise ATT&CK techniques and six case-to-technique assignments:

| Case | Technique | Evidence basis | Boundary |
|---|---|---|---|
| 01 | [T1110.001 — Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | Five incorrect-password network logons to one test account | Not password spraying; no successful logon or compromise |
| 02 | [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) | PowerShell interpreter execution with encoded command argument | Benign decoded script; no malicious payload established |
| 02 | [T1027.010 — Command Obfuscation](https://attack.mitre.org/techniques/T1027/010/) | Base64 command-line argument passed using `-EncodedCommand` | Encoding observed; adversarial evasion intent not established |
| 03 | [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) | PowerShell parent and child interpreter activity | Benign marker command only |
| 03 | [T1059.003 — Windows Command Shell](https://attack.mitre.org/techniques/T1059/003/) | `cmd.exe` intermediate process in both branches | No malicious command execution established |
| 04 | [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | Controlled Nmap SYN scan across multiple TCP ports, corroborated by Event 5157 | Filtered ports are not confirmed open; no exploit or compromise |

Technique-ID validity and case-specific evidence support are assessed separately in the reviewed workbook. The cases describe observed behavior in authorized tests, not confirmed adversary activity.

## Limitations and cleanup notes

- **Splunk alerting:** The current Splunk Free setup did not provide native scheduled alerting. Saved reports and the dashboard are manual investigation views, not automated notifications.
- **Dashboard time range:** Saved reports use a fixed `earliest=-7d` horizon. The dashboard's global time picker does not override that fixed search modifier.
- **Case 01 cleanup:** The temporary inbound SMB allow-rule removal status was not confirmed in the reviewed evidence. Verify the rule has been removed or disabled in the local lab before considering the environment fully cleaned up.
- **Case 02 timestamps:** The console `Get-Date` value and SIEM event timestamps differed by approximately 13 hours 30 minutes. The discrepancy remains documented; no normalized timeline has been invented. The abbreviated `-enc` switch was included in the query but was not separately tested.
- **Case 03 validation scope:** Two benign process-chain branches from one controlled test were validated. This does not establish production precision, recall, or false-positive rate. The join-style query is intended for the small lab dataset.
- **Case 04 interpretation:** Nmap reported the tested ports as filtered/no-response. Filtered does not mean open or closed. Event 5157 direction was not decoded, so the report does not infer inbound/outbound direction.

## Repository structure

```text
Windows-SOC-Home-Lab/
├── README.md
├── docs/
│   ├── architecture.png
│   ├── architecture.svg
│   ├── Master-SOC-Summary.pdf
│   ├── Master-SOC-Summary.docx
│   ├── MITRE-ATTACK-Matrix.xlsx
│   └── case-reports/
│       ├── Case01-Repeated-Network-Logon-Failures.pdf
│       ├── Case02-PowerShell-Encoded-Command-Execution.pdf
│       ├── Case03-PowerShell-CMD-PowerShell-Process-Chain.pdf
│       └── Case04-Blocked-TCP-Multi-Port-Reconnaissance.pdf
├── cases/
│   ├── Case01.md
│   ├── Case02.md
│   ├── Case03.md
│   └── Case04.md
├── detections/
│   ├── Case01.spl
│   ├── Case02.spl
│   ├── Case03.spl
│   └── Case04.spl
├── validation/
│   └── cross-source-correlation.spl
├── evidence/
│   └── screenshots/
├── configs/
│   └── README.md
└── .gitignore
```

Additional supporting documents are retained in `docs/` to explain lab setup, screenshot redaction, and publishing checks.

## Reuse and safety

These templates are intended for learning and adaptation in authorized environments. Confirm local field extraction, data sources, time bounds, host filters, and expected result behavior before operational use. Do not upload raw `.evtx`, `.pcap`, `.pcapng`, `.etl`, unsanitized event JSON, credentials, tokens, certificates, or private machine configuration.
