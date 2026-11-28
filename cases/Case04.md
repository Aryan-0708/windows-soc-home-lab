# Case 04 — Blocked TCP Multi-Port Reconnaissance

**Saved report:** `SOC - Blocked TCP Multi-Port Reconnaissance`  
**Outcome:** Detection passed for an authorized controlled Nmap scan.  
**ATT&CK:** [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/) (controlled scan behavior mapping only).

## Objective

Detect repeated Windows Filtering Platform blocked TCP connection attempts from one source to one destination across at least three distinct destination ports in a rolling five-minute window.

## Controlled scenario and evidence

A Kali lab VM performed an Nmap TCP SYN scan (`-sS`, `-T2`) against the Windows target's top 20 TCP ports. Nmap reported all 20 tested ports as `filtered` / no-response. Windows Security Event ID 5157 recorded blocked connection attempts from the scan source to the target.

In the qualifying rolling five-minute window, the report recorded 12 blocked attempts across three distinct destination ports: 135, 139 and 445. The saved detection returned eight event-level rows after the threshold was met. A broader seven-day review showed 14 matching source-to-target Event 5157 records; two later records involved port 445 only and did not form the three-port burst.

## Detection and result

The saved SPL filters Event 5157 for TCP (`Protocol=6`), groups by source, destination and protocol, and uses `streamstats time_window=5m` to count attempts and distinct destination ports. The threshold is three distinct ports. Reference search: [`Case04.spl`](../detections/Case04.spl).

## Analyst assessment

T1046 is supported as observed network service discovery behavior because the controlled scan probed multiple target ports. The Event 5157 data corroborates blocked attempts. `Filtered` does not mean open: Nmap could not determine the open/closed state because filtering prevented a conclusive response.

No port was confirmed open; no successful connection, exploit, compromise, or unauthorized intent was established. The target-side Event 5157 Application field does not prove that Nmap ran on the Windows target.

## Follow-up and limitations

- Event 5157 direction was not decoded; do not label the flow inbound/outbound without examining the original event fields.
- Validate the WFP filter metadata and correlate with network telemetry if investigating a real alert.
- Authorized vulnerability scanners and inventory tools may trigger similar patterns; baseline before operational deployment.
