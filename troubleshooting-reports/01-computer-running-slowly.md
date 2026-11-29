# Troubleshooting Report #01 — Computer Running Slowly

**Status:** Resolved  
**Issue:** Workstation is lagging heavily and applications are freezing.

## 1. Reported Problem

A user reported severe system slowness and unresponsive applications on `CLIENT01`.

## 2. Initial Investigation

- Asked the user when the slowness started and whether any new apps or tasks were launched.
- Opened **Task Manager** (`Ctrl + Shift + Esc`) → **Processes** tab and sorted by **CPU** usage (highest to lowest).

## 3. Findings

A runaway **Windows PowerShell** background process was consuming 80–100% of CPU resources, starving other applications.

![High CPU Before](../screenshots/01-slow-pc-before.png)

## 4. Resolution

Right-clicked the high-CPU **Windows PowerShell** process in Task Manager and selected **End task**.

## 5. Verification

Monitored Task Manager and confirmed CPU utilization dropped back to normal idle levels (<15%) and desktop responsiveness returned.

![Normal CPU After](../screenshots/01-slow-pc-after.png)

## 6. Tools Used

Task Manager.

## 7. What I Learned

Sorting Task Manager by CPU, Memory, and Disk quickly identifies resource-hogging processes before escalating to hardware or OS-level fixes.
