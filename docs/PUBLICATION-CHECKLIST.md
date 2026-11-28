# GitHub publication checklist

## Package checks completed

- [x] Updated the README to reflect the final repository contents and included screenshots.
- [x] Included the four detailed case-report PDFs and their Markdown summaries.
- [x] Included the master SOC summary in PDF and editable DOCX formats.
- [x] Included the reviewed MITRE ATT&CK workbook and both architecture formats (PNG/SVG).
- [x] Included six redacted Splunk screenshots with captions and a redaction guide.
- [x] Reviewed Markdown, SPL, SVG, and document text for private IP addresses, machine-specific Windows paths, account/user labels, GUIDs, and credential-like strings.
- [x] Checked the workbook's sheets and content; no external workbook links or comments were found.
- [x] Confirmed no raw EVTX, PCAP/PCAPNG, ETL, raw event JSON, credential files, local Splunk configuration, or unsanitized Sysmon XML is included.

## Operator-side checks before making the repository public

- [ ] Confirm the temporary inbound SMB TCP 445 allow-rule used for Case 01 has been removed or disabled on the local Windows lab VM. The supplied evidence did not confirm its cleanup state; this cannot be verified from the repository files.
- [ ] Keep the Case 02 approximately 13-hour-30-minute console/SIEM timestamp discrepancy clearly disclosed unless it is independently resolved. Do not invent a corrected timeline.
- [ ] Review the final staged-file list in GitHub Desktop or `git status --short` before publishing.
- [ ] Confirm that the repository visibility is intentionally set to Public only after the checks above.

## Evidence and scope safeguards

- Do not publish original unredacted screenshots, raw event exports, packet captures, private configuration, credentials, tokens, or personal paths.
- Keep the supplemental PID-normalized cross-source validation separate from the GUID-based process-chain analytic.
- Do not infer inbound/outbound direction or open services from the Case 04 Event 5157 and Nmap filtered evidence.
- Describe all four scenarios as controlled lab simulations; do not describe them as a production deployment or real breach investigation.
