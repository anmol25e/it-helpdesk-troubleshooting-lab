# Troubleshooting Report #05 — Incorrect IP Configuration

**Status:** Resolved  
**Issue:** Workstation cannot communicate with any corporate resources after a manual IP change.

## 1. Reported Problem

A user reported total loss of access to company servers on `CLIENT01`.

## 2. Initial Investigation

- Asked if any network settings were recently modified.
- Ran `ipconfig /all` and `ping 10.0.2.10` in Command Prompt.

## 3. Findings

`ipconfig /all` showed `DHCP Enabled: No` and a static IP (`192.168.50.25`) on the wrong subnet, preventing communication with the `10.0.2.0/24` corporate network.

![Wrong IP Before](../screenshots/05-wrong-ip-before.png)

## 4. Resolution

Opened `ncpa.cpl` → **Ethernet** → **IPv4 Properties**, switched to **Obtain an IP address automatically** (retaining Preferred DNS `10.0.2.10`), and ran `ipconfig /renew`.

## 5. Verification

Ran `ipconfig /all` and `ping 10.0.2.10`. Confirmed `DHCP Enabled: Yes`, a valid `10.0.2.x` IP address, Default Gateway `10.0.2.1`, and `0%` packet loss to `DC01`.

![Correct IP After](../screenshots/05-wrong-ip-after.png)

## 6. Tools Used

Command Prompt (`ipconfig /all`, `ipconfig /renew`, `ping`), Network Connections (`ncpa.cpl`).

## 7. What I Learned

Checking `DHCP Enabled` and comparing the assigned subnet against the expected corporate range in `ipconfig /all` immediately catches static IP misconfigurations.
