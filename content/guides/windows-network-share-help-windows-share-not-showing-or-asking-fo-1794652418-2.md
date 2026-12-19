---
title: "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
description: "Isolate whether a missing share or credential prompt is name resolution, SMB service, or authentication by testing the SMB connection directly."
seo_title: "Test SMB Directly When a Windows Share Is Missing or Prompts"
seo_description: "Isolate whether a missing share or credential prompt is name resolution, SMB service, or authentication by testing the SMB connection directly."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: "2026-11-14T19:58:38+08:00"
publishDate: "2026-11-14T19:58:38+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

When a Windows share does not appear in File Explorer, or appears only after a credential prompt that rejects a correct account, the fault is usually one of three layers: name resolution, the SMB service itself, or stored credentials. **Windows Share Not Showing or Asking for Credentials: Test SMB Directly** is the fastest way to decide which layer is failing, because a direct SMB test bypasses Explorer's browsing and cached credential behavior.

## Quick triage before you change anything

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Share invisible in Network, but `\\server\share` opens | Network discovery or browsing is blocked | Test the UNC path directly in Run (Win+R) |
| Prompt appears repeatedly and rejects the correct password | Stale credential in Credential Manager | `cmdkey /list` for the target server |
| `net use` returns System error 53 | Name resolution or SMB port 445 blocked | `ping` the host and `Test-NetConnection -Port 445` |
| Error 5 (access denied) after a successful connection | Share or NTFS permissions | Check share permissions and the account's group membership |
| Works by IP but not by hostname | DNS or NetBIOS name resolution | Compare `\\192.168.1.20\share` with `\\fileserver\share` |

## Test the SMB path directly

Open an elevated Command Prompt or PowerShell and work from the bottom up. Start with name resolution, then the port, then the session.

```powershell
# 1. Resolve the name
ping fileserver
Resolve-DnsName fileserver

# 2. Confirm SMB is reachable on port 445
Test-NetConnection -ComputerName fileserver -Port 445

# 3. List existing SMB sessions and connections
net use

# 4. Attempt a direct connection with explicit credentials
net use \\fileserver\share /user:DOMAIN\username *

# 5. Inspect stored credentials
cmdkey /list
```

If step 1 fails, the problem is DNS or NetBIOS, not SMB. If step 2 reports `TcpTestSucceeded : False`, a firewall, router ACL, or disabled SMB service is blocking port 445. If step 4 returns error 5, the connection reached the server and authentication or permissions failed. If step 4 succeeds but Explorer still prompts, the issue is cached credentials or Explorer's browsing cache, not the share.

On the server side, confirm the SMB service and share exist:

```powershell
Get-Service LanmanServer
Get-SmbShare
Get-SmbShareAccess -Name "share"
```

If `Get-SmbShare` does not list the share, the problem is on the host, not the client. Review the server's System and SMBClient logs in Event Viewer under Applications and Services Logs > Microsoft > Windows > SMBServer and SMBClient.

## Repair steps and verification

Back up before changing anything. Export stored credentials and note current share permissions:

```powershell
cmdkey /list > C:\temp\cred-backup.txt
Get-SmbShareAccess -Name "share" > C:\temp\share-access-backup.txt
```

Then apply the fix that matches your triage result:

1. **Name resolution:** add a DNS A record or a hosts entry at `C:\Windows\System32\drivers\etc\hosts` for the server.
2. **Port 445 blocked:** allow File and Printer Sharing in Windows Defender Firewall on the server and check any network ACL between subnets.
3. **Stale credentials:** remove the cached entry with `cmdkey /delete:fileserver`, then reconnect with `net use \\fileserver\share /user:DOMAIN\username *`.
4. **Permission failure:** grant the account access under Share Permissions and confirm NTFS permissions on the underlying folder.

**Verification pass condition:** `net use` shows the connection with no error, `Test-NetConnection -Port 445` returns `TcpTestSucceeded : True`, and opening `\\fileserver\share` in File Explorer lists files without a prompt. If all three pass, the share is working; if Explorer still prompts, clear the credential cache again and sign out and back in.

**Rollback:** restore the hosts file from its backup, re-add removed credentials with `cmdkey /add:fileserver /user:DOMAIN\username /pass`, and revert share permissions using the exported access list. Keep the backup files until the connection has survived a reboot.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## When the direct test passes but Explorer still fails

A successful `net use` with a failing Explorer view points to cached browsing data or a credential conflict. Clear the credential entry, restart the Workstation service (`net stop workstation` then `net start workstation`), and retry. If the share remains invisible, review [Shared Folder Invisible to Another PC: Diagnose the Missing Share](/guides/windows-network-share-help-windows-shared-folder-not-accessible-1794652429-4/) for discovery-specific causes. For repeated password loops, see [Windows Share Keeps Asking for Credentials: Fix the Rejected Password Loop](/guides/windows-network-share-help-windows-share-keeps-asking-for-credent-1794646002-1/). If the correct account is rejected outright, [SMB Share Access Denied: When the Correct Account Is Rejected](/guides/windows-network-share-help-smb-share-access-denied-1794646006-2/) covers permission-side isolation.

For environments with multiple subnets, domain controllers, or VPN links, the [diagnostic kit](/diagnostic-kit/) provides a structured capture of these checks. If you need help interpreting the results, you can [request a consultation](/#consult).

## FAQ

### Why does the share appear by IP but not by hostname?

Name resolution is failing. The SMB service is reachable, but the client cannot map the hostname to an address. Add a DNS record or hosts entry, then retest with `ping` and `net use`.

### Why does `net use` succeed but File Explorer still asks for credentials?

Explorer is using a cached credential or stale browsing session. Run `cmdkey /list`, delete the entry for the server, restart the Workstation service, and reconnect.

### What does System error 53 mean?

Error 53 indicates the network path was not found. It usually means the hostname did not resolve or port 445 is blocked. Confirm with `Test-NetConnection -Port 445` before changing permissions.

### Should I disable SMB signing or downgrade SMB versions to fix this?

No. Disabling signing or forcing an older SMB version weakens security and rarely fixes a credential or visibility problem. Fix name resolution, firewall rules, or stored credentials instead.
