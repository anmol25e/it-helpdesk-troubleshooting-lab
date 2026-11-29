# Troubleshooting Report #03 — No Internet / Network Connection

**Status:** Resolved  
**Issue:** Workstation has completely lost network connectivity.

## 1. Reported Problem

A user reported they cannot reach company servers or network resources from `CLIENT01`.

## 2. Initial Investigation

- Asked whether other nearby workstations were affected (to rule out a wider outage).
- Opened **Command Prompt** and ran `ipconfig` and `ping 10.0.2.10`.
- Checked adapter status in **Network Connections** (`ncpa.cpl`).

## 3. Findings

`ipconfig` reported `Media disconnected` with no active IPv4 address, and `ping 10.0.2.10` returned `PING: transmit failed. General failure.` The Ethernet adapter/virtual cable was disconnected.

![No Network Before](../screenshots/03-no-network-before.png)

## 4. Resolution

Re-enabled the Ethernet adapter / reconnected the network cable and ran `ipconfig /renew` in Command Prompt.

## 5. Verification

Ran `ipconfig` and `ping 10.0.2.10`. Confirmed a valid `10.0.2.x` IPv4 address was assigned and `ping 10.0.2.10` returned 4/4 replies (`0% loss`).

![Network Restored After](../screenshots/03-no-network-after.png)

## 6. Tools Used

Command Prompt (`ipconfig`, `ping`), Network Connections (`ncpa.cpl`).

## 7. What I Learned

`Media disconnected` and `General failure` point directly to a physical link or disabled adapter issue rather than a DNS or routing problem.
