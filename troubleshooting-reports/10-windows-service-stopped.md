# Troubleshooting Report #10 — Windows Service Stopped

**Status:** Resolved  
**Issue:** Windows Update service (`wuauserv`) is stopped and updates cannot run.

## 1. Reported Problem

A user reported that Windows Updates were failing to check or install on `CLIENT01`.

## 2. Initial Investigation

- Opened **PowerShell (Run as Administrator)** and queried the Windows Update service using `Get-Service -Name wuauserv`.

## 3. Findings

`Get-Service` reported `Status : Stopped` for `wuauserv` (`Windows Update`).

![Service Stopped Before](../screenshots/10-service-stopped-before.png)

## 4. Resolution

Started the service via PowerShell using `Start-Service -Name wuauserv` and confirmed it was not set to Disabled in `services.msc`.

## 5. Verification

Re-ran `Get-Service -Name wuauserv` and confirmed `Status : Running`.

![Service Running After](../screenshots/10-service-stopped-after.png)

## 6. Tools Used

PowerShell (`Get-Service`, `Start-Service`), Services (`services.msc`).

## 7. What I Learned

Managing Windows services through PowerShell is faster than navigating GUI consoles and scales easily to remote troubleshooting.
