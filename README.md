# NJRAT-SOVIET-VERSION

## Technical Analysis and Defense Research README

> **DISCLAIMER**: This document is provided strictly for cybersecurity research, malware analysis, and defensive engineering purposes. NJRAT-SOVIET-VERSION is a modified variant of the njRAT (Bladabindi) remote access trojan. Unauthorized use, deployment, or distribution of this tool is illegal and strictly prohibited. The authors of this document do not condone or support any malicious activity.

---

## Overview

NJRAT-SOVIET-VERSION is a customized build derived from the leaked njRAT source code. Public repository records show a variant named "njRAT-soviet" exists on GitHub, described as njRAT v11. The njRAT family itself (also known as Bladabindi) is a .NET-based remote access trojan first observed around 2012-2013, primarily used against targets in the Middle East. It operates on a client-server (stub-controller) model over TCP/IP, allowing a controller to manage connected client instances and exchange commands and data.

| Attribute | Details |
|---|---|
| Family | njRAT (Bladabindi) - Modified Variant |
| Variant Name | NJRAT-SOVIET-VERSION |
| Implementation | .NET (MSIL) |
| Target Platform | Windows |
| First Observed (njRAT family) | 2012-2013 |
| Source Status | Leaked and widely customized |

---

## Variant Context

The "SOVIET" designation appears in public repository naming for njRAT builds. A GitHub repository titled "shga3/njRAT-soviet" documents njRAT v11 characteristics including client-server session flow, command and telemetry exchange, and persistence mechanisms. Other njRAT variants with regional or thematic naming (such as "Platinum Edition" and Russified builds) are also publicly indexed. No verified technical reporting currently attributes the "SOVIET" variant to a specific threat actor or campaign.

---

## Core Capabilities

njRAT variants share a consistent feature set documented by MITRE ATT&CK and malware analysis reports:

- **Keylogging**: Captures victim keystrokes
- **Credential Theft**: Extracts passwords saved in web browsers
- **Camera and Microphone Access**: Enumerates video capture drivers and captures audio/video
- **File Management**: Browse, upload, download, and delete files
- **Command Execution**: Launches command shell and PowerShell commands
- **Registry Manipulation**: Modifies registry for persistence and configuration
- **Process Control**: Lists, starts, and terminates processes
- **Screen Capture**: Takes screenshots of the victim desktop
- **USB Propagation**: Can spread through removable drives

---

## Persistence and Evasion Mechanisms

Analysis of njRAT samples reveals common persistence and evasion techniques:

- **Registry Run Keys**: Adds entries to Windows startup registry keys
- **Startup Folder**: Drops executable in Windows Startup directory
- **Active Setup**: Uses Active Setup registry key for persistence
- **UAC Bypass**: Employs cmstp.exe with INF files to bypass User Account Control
- **Defense Impairment**: Adds Windows Defender exclusions and modifies firewall rules
- **Process Injection**: Injects payload into legitimate processes such as aspnet_compiler.exe
- **Geofencing**: Checks computer location settings via registry country code
- **Anti-Analysis**: Detects sandbox environments through processor information and system language checks

---

## Command and Control

njRAT uses TCP communication with configurable C2 endpoints. Documented indicators include:

- **Default C2 Port**: 1177/TCP in some builds
- **Non-Standard Ports**: Variants use ports such as 1111, 7488, and 41127
- **Dynamic DNS**: Utilizes services like duckdns.org for C2 resolution
- **Fast Flux DNS**: Has been observed using fast flux for C2 IP resolution
- **Base64 Encoding**: C2 traffic may use Base64 encoding

---

## Detection and Mitigation

### Host-Based Indicators

- Suspicious .NET assemblies in `%APPDATA%`, `%TEMP%`, or Startup folders
- Registry Run key persistence pointing to unsigned binaries
- Unusual outbound connections on non-standard ports
- Process injection into legitimate system binaries
- Windows Defender exclusion modifications

### Network Indicators

- Periodic beaconing to hardcoded C2 endpoints
- Non-standard HTTP/HTTPS URI patterns
- Connections to dynamic DNS domains
- TCP traffic on ports such as 1177, 1111, or other non-standard ports

### Mitigations

- Enforce application allowlisting
- Monitor registry autorun locations
- Deploy EDR with behavioral detection for RAT-like activity
- Block known C2 indicators via threat intelligence feeds
- Restrict outbound connections on non-standard ports
- Disable unnecessary .NET execution paths where feasible

---

## Legal Notice

This document is published for defensive security research. NJRAT-SOVIET-VERSION is malicious software. Possession, distribution, or use of this tool outside of authorized research environments may violate computer fraud and abuse laws in your jurisdiction. The authors assume no liability for misuse.

---

## References

- MITRE ATT&CK: S0385 (njRAT)
- GitHub: shga3/njRAT-soviet technical overview
- Triage analysis: njRAT/Bladabindi sample behavior
- Joe Sandbox: njRAT multi-stage infection analysis
- CraftedSignal: NjRAT C2 infrastructure and payload updates
- Wikipedia: njRAT overview and history
