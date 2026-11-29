# Troubleshooting Report #09 — Disk Almost Full

**Status:** Resolved  
**Issue:** Low-disk-space warnings and reduced free capacity on drive `C:`.

## 1. Reported Problem

A user reported low-storage warnings and slow file saves on their primary drive (`C:`).

## 2. Initial Investigation

- Opened **Disk Management** (`Win + X`) to inspect partition health and free space on `C:`.
- Checked **File Explorer → This PC** and inspected `C:\Temp` for oversized files.

## 3. Findings

An oversized 5 GB temporary log dump (`C:\Temp\large_log_dump.tmp`) was consuming available space on `C:`.

![Disk Space Before](../screenshots/09-disk-space-before.png)

## 4. Resolution

Deleted `C:\Temp\large_log_dump.tmp` via elevated Command Prompt and ran **Disk Cleanup** (`cleanmgr`) to purge temporary files and the Recycle Bin.

## 5. Verification

Refreshed **Disk Management** and **This PC**, confirming ~5 GB of free space was immediately reclaimed on `C:`.

![Disk Space After](../screenshots/09-disk-space-after.png)

## 6. Tools Used

Disk Management, Disk Cleanup (`cleanmgr`), Command Prompt (`del`), File Explorer.

## 7. What I Learned

Combining Disk Management with targeted cleanup of temporary directories resolves low-space alerts without risking user data.
