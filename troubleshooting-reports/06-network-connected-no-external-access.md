# Troubleshooting Report #06 — Network Connected, No External Access

**Status:** Resolved  
**Issue:** Adapter shows "Connected" and local LAN responds, but routed/external traffic fails.

## 1. Reported Problem

A user reported that their network status shows "Connected" (simulated via VirtualBox Ethernet adapter), yet they cannot reach anything outside the local subnet.

## 2. Initial Investigation

- Ran `Test-NetConnection 10.0.2.10` (local LAN) and `Test-NetConnection 8.8.8.8` (external) in PowerShell.
- Started a live capture in **Wireshark** on the Ethernet interface and filtered with `arp or icmp`.

## 3. Findings

Local LAN connectivity to `10.0.2.10` succeeded, but external traffic failed. Wireshark showed `CLIENT01` (`10.0.2.25`) repeatedly broadcasting unanswered ARP requests (`Who has 10.0.2.254?`), proving the configured Default Gateway (`10.0.2.254`) did not exist.

![Wireshark ARP Failure](../screenshots/06-wireshark-gateway-failure.png)

## 4. Resolution

Switched IPv4 back to **Obtain an IP address automatically** in `ncpa.cpl` to restore the valid Default Gateway (`10.0.2.1`).

## 5. Verification

Ran `ipconfig`, `Test-NetConnection 10.0.2.10`, and `Test-NetConnection 10.0.2.10 -Port 53` in PowerShell. Confirmed Default Gateway `10.0.2.1` was restored and both ICMP and TCP port 53 tests returned `True`.

![Network Diagnostics After](../screenshots/06-network-diagnostics-after.png)

## 6. Tools Used

Wireshark, PowerShell (`Test-NetConnection`), Command Prompt (`ipconfig`), Network Connections (`ncpa.cpl`).

## 7. What I Learned

Wireshark ARP captures visually confirm gateway failures when Windows still reports an active link, and `Test-NetConnection -Port 53` verifies service-level reachability beyond basic ping.
