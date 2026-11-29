# IT Help Desk Troubleshooting & Support Lab

## 1. Project Overview

This project simulates working as a **Level 1 IT Support Technician** in a corporate Windows environment (`novatech.local`). Rather than simply listing troubleshooting tools on a resume, this repository documents **12 realistic end-user support tickets**—covering system performance, application crashes, networking, DNS, packet analysis, hardware/drivers, storage, Windows services, file permissions, and security escalation—from initial investigation to verified resolution.

### Repository Structure

```text
it-helpdesk-troubleshooting-lab/
├── README.md
├── screenshots/
└── troubleshooting-reports/
    ├── 01-computer-running-slowly.md
    ├── 02-application-crashing.md
    ├── 03-no-network-connection.md
    ├── 04-dns-not-resolving.md
    ├── 05-incorrect-ip-configuration.md
    ├── 06-network-connected-no-external-access.md
    ├── 07-printer-not-responding.md
    ├── 08-no-audio-output.md
    ├── 09-disk-almost-full.md
    ├── 10-windows-service-stopped.md
    ├── 11-shared-folder-access-denied.md
    └── 12-suspicious-email-reported.md
```

---

## 2. Lab Environment & Tools Used

| Category                      | Tools / Environment                                                                                                                           |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Workstation**               | Windows 11 Enterprise Evaluation (`CLIENT01`) in Oracle VirtualBox                                                                            |
| **Domain Controller**         | Windows Server 2022 (`DC01`, `10.0.2.10`, `novatech.local`) on `NatNetwork` (`10.0.2.0/24`)                                                   |
| **Command-Line & Scripting**  | Command Prompt (`ipconfig`, `ping`, `nslookup`, `sfc`, `whoami`, `fsutil`), PowerShell (`Test-NetConnection`, `Get-Service`, `Start-Service`) |
| **Windows Diagnostics**       | Task Manager, Event Viewer, Device Manager, Disk Management, Disk Cleanup (`cleanmgr`), Services (`services.msc`)                             |
| **Network & Packet Analysis** | Wireshark (ARP & ICMP packet inspection), Network Connections (`ncpa.cpl`)                                                                    |
| **Identity & Access**         | Active Directory Users and Computers (ADUC), NTFS Security Permissions                                                                        |

---

## 3. Troubleshooting Cases (12 Support Scenarios)

| #      | Scenario                              | Primary Tools Used                               | Report                                                                                                           |
| ------ | ------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **01** | Computer Running Slowly               | Task Manager                                     | [01-computer-running-slowly.md](troubleshooting-reports/01-computer-running-slowly.md)                           |
| **02** | Application Crashing                  | Event Viewer (`Event ID 1000`), `sfc /scannow`   | [02-application-crashing.md](troubleshooting-reports/02-application-crashing.md)                                 |
| **03** | No Internet / Network Connection      | `ipconfig`, `ping`, `ncpa.cpl`                   | [03-no-network-connection.md](troubleshooting-reports/03-no-network-connection.md)                               |
| **04** | DNS Not Resolving                     | `nslookup`, `ping`, `ipconfig /flushdns`         | [04-dns-not-resolving.md](troubleshooting-reports/04-dns-not-resolving.md)                                       |
| **05** | Incorrect IP Configuration            | `ipconfig /all`, `ipconfig /renew`, DHCP         | [05-incorrect-ip-configuration.md](troubleshooting-reports/05-incorrect-ip-configuration.md)                     |
| **06** | Network Connected, No External Access | Wireshark (`arp or icmp`), `Test-NetConnection`  | [06-network-connected-no-external-access.md](troubleshooting-reports/06-network-connected-no-external-access.md) |
| **07** | Printer Not Responding                | `services.msc` (Print Spooler), Windows Settings | [07-printer-not-responding.md](troubleshooting-reports/07-printer-not-responding.md)                             |
| **08** | No Audio Output                       | Device Manager                                   | [08-no-audio-output.md](troubleshooting-reports/08-no-audio-output.md)                                           |
| **09** | Disk Almost Full                      | Disk Management, `cleanmgr`, File Explorer       | [09-disk-almost-full.md](troubleshooting-reports/09-disk-almost-full.md)                                         |
| **10** | Windows Service Stopped               | PowerShell (`Get-Service`, `Start-Service`)      | [10-windows-service-stopped.md](troubleshooting-reports/10-windows-service-stopped.md)                           |
| **11** | User Cannot Access Shared Folder      | `whoami /groups`, ADUC, NTFS Permissions         | [11-shared-folder-access-denied.md](troubleshooting-reports/11-shared-folder-access-denied.md)                   |
| **12** | Suspicious Email Reported             | Phishing Triage, IOC Collection, SOC Escalation  | [12-suspicious-email-reported.md](troubleshooting-reports/12-suspicious-email-reported.md)                       |

---

## 4. What I Learned

- **Isolate layers methodically:** Testing IP connectivity (`ping 10.0.2.10`) before DNS (`nslookup`) or port checks (`Test-NetConnection -Port 53`) immediately narrows down whether an outage is physical, IP/routing, or DNS-related.
- **Packet captures remove guesswork:** Inspecting unanswered ARP broadcasts in Wireshark (`Who has 10.0.2.254?`) directly proved an invalid default gateway when the OS still reported the adapter as "Connected."
- **Logs tell the real story:** Filtering Event Viewer by Event ID (`1000` for app crashes) and checking `whoami /groups` for missing security tokens turns vague user complaints into actionable root causes.
- **Security awareness is an L1 responsibility:** Containing a phishing email, preserving headers/IOCs, and escalating to Tier 2/SOC without deleting evidence protects the entire organization.
