# Troubleshooting Report #07 — Printer Not Responding

**Status:** Resolved  
**Issue:** Printers are missing/unavailable in Windows and documents will not print.

## 1. Reported Problem

A user reported that no printers appear when trying to print from Notepad.

## 2. Initial Investigation

- Tested printing from Notepad (`Ctrl + P`) and checked **Settings → Bluetooth & devices → Printers & scanners**.
- Opened **Services** (`services.msc`) and checked the **Print Spooler** service.

## 3. Findings

The **Print Spooler** service was in a `Stopped` state, preventing Windows from enumerating printers or processing print jobs.

![Print Spooler Stopped](../screenshots/07-printer-before.png)

## 4. Resolution

In `services.msc`, opened **Print Spooler** properties, confirmed **Startup type** was set to **Automatic**, and clicked **Start**.

## 5. Verification

Confirmed **Print Spooler** status changed to `Running`, **Microsoft Print to PDF** reappeared as Ready in Windows Settings, and a test print from Notepad succeeded.

![Printer Restored After](../screenshots/07-printer-after.png)

## 6. Tools Used

Services (`services.msc`), Windows Settings, Notepad.

## 7. What I Learned

Always check the **Print Spooler** service first when all printers disappear or fail simultaneously on a Windows workstation.
