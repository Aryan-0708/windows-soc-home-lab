# Sanitized Splunk screenshots

These files are redacted copies of the original Splunk captures shared for this portfolio. The source images were not modified. Redactions are opaque and irreversible; they cover private IP addresses, a test account name, endpoint hostname/user, process GUIDs, and full encoded command content where visible.

| File | Evidence shown |
|---|---|
| `01-soc-overview-dashboard.png` | Four-panel SOC overview dashboard; sensitive values masked in each panel. |
| `02-repeated-network-logon-failures.png` | Saved Case 01 report; account and source IP masked; failure count retained. |
| `03-powershell-encoded-command.png` | Saved Case 02 report; process GUID and endpoint identity masked; process/parent context retained. |
| `04-powershell-cmd-powershell-chain.png` | Saved Case 03 report; original PowerShell GUID masked; two process-chain rows and PIDs retained. |
| `04b-process-chain-right-side.png` | Companion horizontal-scroll capture; CMD/child GUIDs and endpoint username masked; child commands and detected chain retained. |
| `05-blocked-tcp-multi-port-reconnaissance.png` | Saved Case 04 report; source/destination IPs masked; TCP ports, rolling counts and detection reason retained. |

Original, unredacted screenshots should remain in a private local archive and must not be added to a public repository. These images are genuine Splunk screenshots; no result values have been fabricated.
