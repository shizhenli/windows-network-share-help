---
title: "SMB Share Access Denied: When the Correct Account Is Rejected"
description: "Fix SMB share access denied when the right account is rejected: isolate NTFS vs share permissions, cached credentials, and SMB signing, then verify safely."
seo_title: "SMB Share Access Denied: Correct Account Still Rejected"
seo_description: "Fix SMB share access denied when the right account is rejected: isolate NTFS vs share permissions, cached credentials, and SMB signing, then verify safely."
keywords:
  - "smb share access denied"
date: "2026-11-14T19:58:38+08:00"
publishDate: "2026-11-14T19:58:38+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

A Windows client can authenticate to a server and still receive **SMB share access denied** the moment it opens the folder, even though the username and password are correct. The most common root cause is not the password at all: it is a mismatch between the identity the client actually presents and the permissions configured on the share or the underlying NTFS folder.

Work through the checks below in order. Each step removes one variable, so you can stop guessing and confirm which layer is rejecting the session.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Prompt reappears immediately after entering correct credentials | Cached or stale credential in Windows Credential Manager | `cmdkey /list` and remove the entry for the server |
| Error 0x80070005 (Access is denied) after a successful login | NTFS permissions on the folder, not the share | Effective permissions on the folder's Security tab |
| Error 5 with a domain account that works elsewhere | Share-level permission missing for that group | Share Permissions tab and `Get-SmbShareAccess` |
| Access works by IP address but fails by hostname | Kerberos/SPN or name resolution mismatch | `nslookup` and `klist` on the client |
| Access works from one PC but not another | Client-side policy, SMB signing, or guest fallback | Compare `Get-SmbClientConfiguration` on both clients |
| Denied only for a mapped drive, works in Explorer by UNC path | Stored credential bound to the drive letter | `net use` output and Credential Manager |

## Reproduce the failure and capture the real error

Before changing anything, reproduce the denial in a way that produces a specific error code. Explorer often shows a generic message, so use the command line.

```powershell
# On the client: test the share directly and capture the error
net use \\fileserver\projects /user:CONTOSO\jdoe *

# Check what credentials Windows currently holds for that server
cmdkey /list | findstr /i fileserver

# Confirm the identity the client is presenting
whoami /user
klist
```

On the server, confirm the share exists and inspect its permissions:

```powershell
Get-SmbShare -Name projects
Get-SmbShareAccess -Name projects
Get-Acl 'D:\Shares\Projects' | Format-List
```

If `net use` returns error 5 or 0x80070005, the authentication succeeded but authorization failed. If it returns a logon failure (error 1326), the problem is credential or identity related, and you should isolate the stored credential first. The guide on [network credentials prompt rejects the correct account](/guides/windows-network-share-help-network-credentials-prompt-1794652422-3/) covers that path in detail.

## Separate share permissions from NTFS permissions

Windows applies the most restrictive result of two permission sets. Share permissions cap what any connection can do; NTFS permissions then filter that down per user. A common mistake is granting `Everyone: Full Control` at the share and assuming access is open, while the NTFS ACL excludes the user's group.

Check both:

- **Share permissions:** `Get-SmbShareAccess -Name projects`. Look for the user's account or a group they belong to, and confirm the access right is not `None`.
- **NTFS permissions:** Folder Properties > Security > Advanced > Effective Access. Enter the user and the server to see the computed result.
- **Group membership:** `whoami /groups` on the client shows the token actually presented, including domain groups. A user added to a group five minutes ago may still hold an old token until they sign out and back in.

If the effective access shows no permission, fix the NTFS ACL rather than widening the share. Widening the share to `Everyone` masks the problem and creates a security gap.

## Check the identity the client actually sends

When the account is correct on paper but rejected in practice, the client is usually sending a different identity than you expect.

1. **Cached credentials.** `cmdkey /list` shows stored entries. Remove the stale one with `cmdkey /delete:fileserver`, then reconnect.
2. **Mapped drive credentials.** An existing mapping may hold its own credential. Run `net use` and remove the mapping with `net use Z: /delete` before retesting.
3. **Guest fallback.** If the server allows guest access and the client falls back to it, the session runs as Guest and is denied. Disable guest fallback on the client with `Set-SmbClientConfiguration -EnableInsecureGuestLogons $false` and retest.
4. **Name resolution and Kerberos.** If access works by IP but fails by hostname, the SPN may be missing or resolving to the wrong host. Run `nslookup fileserver` and `klist` to confirm a Kerberos ticket was issued for the correct name.

For a structured way to test the SMB layer independently of Explorer, see [Windows share rejects correct credentials: test SMB directly](/guides/windows-network-share-help-windows-share-not-showing-or-asking-fo-1794652418-2/).

## Safe repair steps and verification

Apply one change at a time and retest after each. This keeps the cause identifiable if the denial persists.

1. Back up the current ACL before editing: `icacls 'D:\Shares\Projects' /save D:\backup\projects-acl.txt /t`.
2. Correct the NTFS ACL with `icacls` or the Security tab, granting the intended group Modify rather than Full Control unless Full Control is required.
3. Confirm the share permission includes the same group with at least Change access.
4. Clear stale credentials on the client with `cmdkey /delete:fileserver` and remove any old mapping.
5. Reconnect and test read and write separately.

**Verification pass condition:** the user can open the share by UNC path, create a test file, and delete it, and `Get-SmbShareAccess` plus Effective Access both show the expected permission for that user. If read works but write fails, the denial is at the NTFS layer, not authentication.

**Rollback:** if the change makes access worse, restore the saved ACL with `icacls 'D:\Shares\Projects' /restore D:\backup\projects-acl.txt`. For share permissions, re-add the previous group and access level from the output you captured before editing.

## When the denial persists across clients

If several clients are denied while one works, compare client configuration before touching the server. Differences in SMB signing, guest fallback, or credential caching explain most cross-client failures. The guide on [Windows share not showing or asking for credentials](/guides/windows-network-share-help/) walks through isolating the SMB layer when the share itself is not reachable.

For environments with multiple servers, domain controllers, or mixed SMB versions, the [diagnostic kit](/diagnostic-kit/) provides a structured collection of the logs and configuration output needed to compare clients and servers side by side. If you have already worked through these steps and the denial still reproduces, you can [request a consultation](/#consult) with the collected output.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## FAQ

### Why does SMB deny access when the username and password are correct?

Because authentication and authorization are separate steps. A correct password proves identity; the denial means that identity lacks permission on the share or the NTFS folder, or the client presented a different cached identity. Check `cmdkey /list` and Effective Access before resetting the password.

### Does SMB share access denied mean the share permissions are wrong?

Not necessarily. Share permissions and NTFS permissions both apply, and the most restrictive wins. Confirm both with `Get-SmbShareAccess` and the folder's Effective Access tab before changing either.

### Why does access work by IP address but fail by hostname?

A hostname failure usually points to name resolution or Kerberos. If the hostname resolves to the wrong address or the SPN is missing, the client cannot obtain a valid ticket and falls back to NTLM or fails outright. Verify with `nslookup` and `klist`.

### Can a mapped drive cause access denied on a share that works in Explorer?

Yes. A mapped drive can hold its own stored credential that differs from your current logon. Remove the mapping with `net use Z: /delete`, clear the credential with `cmdkey /delete`, and reconnect to test the share directly.
