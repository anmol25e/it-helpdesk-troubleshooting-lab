# Troubleshooting Report #11 — User Cannot Access Shared Folder

**Status:** Resolved  
**Issue:** User `acarter` receives "Access Denied" when opening `\\DC01\IT`.

## 1. Reported Problem

Alex Carter (`acarter`, IT) reported receiving an "Access Denied" error when trying to open `\\DC01\IT` from `CLIENT01`.

## 2. Initial Investigation

- Attempted to open `\\DC01\IT` as `acarter` and reproduced the "Access Denied" error.
- Ran `whoami /groups | findstr /i "SG-"` in Command Prompt on `CLIENT01` to inspect active security group memberships.

## 3. Findings

`SG-IT-Access` was missing from `acarter`'s active security token, causing NTFS permissions on `\\DC01\IT` to block access.

![Shared Folder Denied Before](../screenshots/11-shared-folder-before.png)

## 4. Resolution

Added `acarter` back to `SG-IT-Access` in **Active Directory Users and Computers (ADUC)** on `DC01`, then had the user sign out and sign back in on `CLIENT01` to refresh their Kerberos logon token.

## 5. Verification

Re-ran `whoami /groups | findstr /i "SG-"` (confirming `NOVATECH\SG-IT-Access` appeared) and opened `\\DC01\IT` in File Explorer with full access.

![Shared Folder Restored After](../screenshots/11-shared-folder-after.png)

## 6. Tools Used

Command Prompt (`whoami /groups`), Active Directory Users and Computers (ADUC), File Explorer.

## 7. What I Learned

`whoami /groups` verifies the exact permissions in a user's active session, and users must re-authenticate after group changes so Windows issues a refreshed access token.
