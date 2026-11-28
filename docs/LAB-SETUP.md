# Lab setup summary

This document summarizes the architecture and telemetry state that were verified in the lab. It intentionally avoids machine-specific addresses and private configuration values.

## Roles

| Role label | Function | Components |
|---|---|---|
| Machine A | VMware host | Runs the Windows endpoint VM and Kali Linux VM |
| Windows endpoint VM | Endpoint under investigation | Sysmon + Splunk Universal Forwarder; Windows Security auditing; PowerShell Script Block Logging |
| Machine B | SIEM host | Splunk Enterprise 10.4.2; receiver on TCP 9997; searches the main index |
| Kali Linux VM | Controlled test source | SMB authentication test client; Nmap scan source |

## Verified telemetry

- Sysmon Event ID 1 — process creation
- Sysmon Event ID 3 — network connection
- Sysmon Event ID 22 — DNS query
- Windows Security Event IDs 4624, 4625 and 4688 — successful/failed logons and process creation
- Windows Security Event ID 5157 — Windows Filtering Platform blocked connection
- PowerShell Operational Event ID 4104 — Script Block Logging

The Splunk Universal Forwarder service account was added to Event Log Readers to resolve a Sysmon channel subscription access error. Process Creation success auditing and command-line inclusion were enabled; PowerShell Script Block Logging was enabled.

## Networking cautions

- The Windows VM used VMware NAT.
- Machine A's Wi-Fi address can change after shutdown/reconnection. Recheck it before updating the restricted Windows Firewall remote scope.
- Recheck the Splunk receiver address and TCP 9997 connectivity rather than assuming prior addresses remain valid.
- Do not publish actual network addresses, adapter details, hostnames, or unredacted configuration files.

## Not included in the public repository

The original Sysmon configuration path and local Universal Forwarder `inputs.conf` are machine-specific. Do not copy those files directly. Prepare sanitized, portable configuration examples only after reviewing every path, host, input source, output destination, user context and secret.
