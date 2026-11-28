# Screenshot guide — public portfolio evidence

Screenshots are **recommended, not mandatory**. They make the project easier to evaluate, but only publish a small, readable and genuinely captured set. Do not manufacture screenshots or edit result values. Mask sensitive fields on a public copy while preserving an untouched original privately.

## Recommended set

| Suggested filename | Capture | What it demonstrates |
|---|---|---|
| `01-soc-overview-dashboard.png` | Splunk Dashboard Studio in View mode, showing all four titled panels. It is acceptable to use two captures if the full dashboard cannot be read in one image. | The four saved reports were added to the SOC overview dashboard. |
| `02-repeated-network-logon-failures.png` | Saved report result table with the qualifying failure count and last-failure field visible. | The Event ID 4625 threshold detection returned its expected summarized result. |
| `03-powershell-encoded-command.png` | Saved report row showing process image, PID/parent context and detection reason. | The encoded-command process match was returned. |
| `04-powershell-cmd-powershell-chain.png` | Saved report table showing the two PowerShell → CMD → PowerShell branches and process parent/child relationships. | The process-chain search returned two controlled branches. |
| `05-blocked-tcp-multi-port-reconnaissance.png` | Saved report output showing the three destination ports, rolling blocked-attempt count and threshold. | The Event ID 5157 multi-port detection returned qualifying rows. |

Optional: one tightly cropped event-details capture showing a representative event ID and key fields, provided it adds evidence not already visible in the result table. Avoid a large bundle of repetitive screenshots.

## Redaction checklist

Before publishing each image, inspect the entire screenshot, including the search bar, event details, table columns, tooltips, side panels, browser chrome, status bar and downloaded filenames. Mask or crop:

- Private IPv4/IPv6 addresses, MAC addresses, hostnames and machine/user profile paths.
- Usernames, account names, email addresses, domain names and personally identifying labels.
- Process GUIDs, ParentProcessGUIDs, long unique identifiers and internal IDs that do not add meaningful evidence.
- Full Base64/encoded command arguments, credentials, tokens, secrets and any personal data.
- Browser URLs or local file paths that reveal the home network or user profile.

For the four cases, preserve the useful analytic fields where safe: event ID, process image, normalized process/parent PID, event category, destination-port count, threshold count and detection reason. Use consistent labels such as `SOURCE_LAB_VM`, `TARGET_WINDOWS_VM` and `LAB_TEST_ACCOUNT` when explanatory labels are needed. Do not replace private values with fabricated values that could be mistaken for real evidence.

## Evidence integrity

1. Keep an unmodified original in a private local archive.
2. Create a separate redacted copy for GitHub.
3. Add a short caption stating what the image proves and what it does not prove.
4. Check the redacted output at full resolution before committing it.
5. Never include raw `.evtx`, `.pcap`, `.pcapng`, `.etl`, raw event JSON, credentials or unsanitized configurations in the public repository.

## Current package status

The public repository now includes six genuine Splunk screenshot PNGs under `evidence/screenshots/`:
the four-panel dashboard, one result view for each of the four detections, and one companion
horizontal-scroll capture for the Case 03 process-chain fields. The images are redacted copies;
original captures remain private.

The included screenshot files are:

- `01-soc-overview-dashboard.png`
- `02-repeated-network-logon-failures.png`
- `03-powershell-encoded-command.png`
- `04-powershell-cmd-powershell-chain.png`
- `04b-process-chain-right-side.png`
- `05-blocked-tcp-multi-port-reconnaissance.png`

The separate Security 4688 / Sysmon Event ID 1 cross-source validation is documented in
`validation/cross-source-correlation.spl` and `validation/README.md`; it is not represented by
a manufactured Splunk screenshot.
