# Troubleshooting Report #02 — Application Crashing

**Status:** Resolved  
**Issue:** `NovaTechCRM.exe` suddenly closed without warning.

## 1. Reported Problem

A user reported that their CRM application (`NovaTechCRM`) crashed unexpectedly during normal use.

## 2. Initial Investigation

- Asked the user if any error message appeared and whether the crash happens repeatedly.
- Opened **Event Viewer** → **Windows Logs** → **Application** and filtered the log for **Error** entries with **Event ID 1000** (Application Error).

## 3. Findings

Event ID `1000` identified the faulting application (`NovaTechCRM.exe`, v2.4.1.0), faulting module (`ucrtbase.dll`), and exception code (`0xc0000409`).

![Event Viewer Error](../screenshots/02-app-crash-event-viewer.png)

## 4. Resolution

Ran System File Checker (`sfc /scannow`) from an elevated Command Prompt to verify and repair Windows runtime libraries (`ucrtbase.dll`) and checked for pending application/OS updates.

## 5. Verification

Confirmed `sfc /scannow` completed cleanly with no unrepairable integrity violations and verified no new Event ID `1000` errors were logged after relaunching.

## 6. Tools Used

Event Viewer (`Event ID 1000`), Command Prompt (`sfc /scannow`).

## 7. What I Learned

Filtering Event Viewer by Event ID `1000` exposes the exact faulting module and exception code needed to distinguish a corrupt OS DLL from a buggy application.
