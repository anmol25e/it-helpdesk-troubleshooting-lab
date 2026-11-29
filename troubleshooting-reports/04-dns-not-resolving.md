# Troubleshooting Report #04 — DNS Not Resolving

**Status:** Resolved  
**Issue:** User can reach servers by IP address, but domain names fail to resolve.

## 1. Reported Problem

A user reported that internal domain resources (`novatech.local`) will not load even though the network appears connected.

## 2. Initial Investigation

- Ran `ping 10.0.2.10` in Command Prompt to test raw IP connectivity.
- Ran `nslookup novatech.local` to test DNS resolution.
- Inspected IPv4 DNS settings in `ncpa.cpl`.

## 3. Findings

`ping 10.0.2.10` succeeded (network connectivity was healthy), but `nslookup novatech.local` timed out because the Preferred DNS server was misconfigured to an invalid address (`10.0.2.99`).

![DNS Failure Before](../screenshots/04-dns-before.png)

## 4. Resolution

Updated the IPv4 **Preferred DNS server** back to `10.0.2.10` (`DC01`) and flushed the local resolver cache with `ipconfig /flushdns`.

## 5. Verification

Re-ran `nslookup novatech.local` and confirmed `dc01.novatech.local` resolved `novatech.local` to `10.0.2.10`.

![DNS Fixed After](../screenshots/04-dns-after.png)

## 6. Tools Used

Command Prompt (`ping`, `nslookup`, `ipconfig /flushdns`), Network Connections (`ncpa.cpl`).

## 7. What I Learned

When IP pings succeed but hostnames fail, the fault is isolated to DNS configuration or the DNS server itself.
