---
title: "Windows Network Share Not Showing? Test SMB Before Resetting Credentials"
description: "Separate a missing share from a credential failure by testing SMB directly, then apply the smallest safe fix and verify access from the client."
seo_title: "Windows Network Share Not Showing: Verify SMB Access First"
seo_description: "Separate a missing share from a credential failure by testing SMB directly, then apply the smallest safe fix and verify access from the client."
keywords:
  - "windows network share not showing"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

When a **windows network share not showing** in File Explorer, the most common root cause is not a broken network: it is a name resolution, session, or stored-credential problem that hides the share or forces a credential prompt before the share list is ever read. File Explorer blends discovery, authentication, and browsing into one view, so a failure in any layer looks like "the share is gone." Testing SMB directly separates those layers.

## Quick triage: what the symptom actually points to

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Share absent from `\\server` list, but `ping server` works | SMB service stopped, firewall blocking 445, or share permissions removed | `Test-NetConnection server -Port 445` and `Get-SmbShare` on the server |
| Credential prompt appears, then rejects the correct password | Stored credential in Credential Manager or a stale SMB session | `cmdkey /list` and `net use` on the client |
| Share visible but opens as empty or access denied | NTFS permissions vs. share permissions mismatch | `icacls` on the folder and `Get-SmbShareAccess` |
| Works by IP, fails by hostname | DNS or NetBIOS name resolution | `nslookup server` and `ping -4 server` |
| Works after reboot, fails later or after sleep | Session dropped, mapped drive not persistent | `net use` output and Task Scheduler logon scripts |

## Isolate the layer with direct SMB tests

Start on the client. These commands do not depend on Explorer's discovery cache, so they tell you whether the server is reachable and whether authentication succeeds.

```powershell
# 1. Confirm the server resolves and SMB port is open
Resolve-DnsName fileserver01
Test-NetConnection fileserver01 -Port 445

# 2. List existing SMB sessions and mapped drives
net use

# 3. List stored credentials that may be overriding your logon
cmdkey /list

# 4. Attempt a direct connection with explicit credentials
net use \\fileserver01\share /user:DOMAIN\jdoe *

# 5. Remove a stale session before retrying
net use \\fileserver01\share /delete
```

On the server, confirm the share exists and the SMB service is running:

```powershell
Get-Service LanmanServer
Get-SmbShare
Get-SmbShareAccess -Name "share"
icacls "D:\Shares\share"
```

If `Test-NetConnection` fails on port 445, the problem is network or firewall, not credentials. Check Windows Defender Firewall inbound rules for "File and Printer Sharing (SMB-In)" and confirm no third-party endpoint protection is blocking SMB. If the port is open but `net use` returns System error 5 (access denied) or 1326 (logon failure), the issue is authentication or permissions. If `net use` succeeds but Explorer still hides the share, the problem is discovery or the Explorer view itself.

For a deeper walkthrough of the authentication branch, see [Windows Share Rejects Correct Credentials: Test SMB Directly to Isolate the Cause](/guides/windows-network-share-help-windows-share-not-showing-or-asking-fo-1794652418-2/). If the prompt keeps reappearing after you enter the right password, the stored credential is usually the culprit; that path is covered in [Windows Share Keeps Asking for Credentials: Fix the Rejected Password Loop](/guides/windows-network-share-help-windows-share-keeps-asking-for-credent-1794646002-1/).

## Check discovery and browsing separately

If direct SMB works but the share is invisible in Explorer's Network view, the failure is in discovery, not access. Confirm these on both client and server:

- Network discovery and File and Printer Sharing are enabled in Control Panel > Network and Sharing Center > Advanced sharing settings.
- The Function Discovery Provider Host (`fdPHost`), Function Discovery Resource Publication (`FDResPub`), SSDP Discovery (`SSDPSRV`), and UPnP Device Host (`upnphost`) services are running.
- The network profile is Private, not Public. A Public profile blocks discovery by default.
- SMB 1.0 is disabled on modern Windows; if an old NAS only speaks SMB1, that is a compatibility decision, not a quick toggle.

A share that is invisible to other machines while direct access works is covered in [Shared Folder Invisible to Another PC: Diagnose the Missing Share](/guides/windows-network-share-help-windows-shared-folder-not-accessible-1794652429-4/).

## Safe repair steps

Apply the smallest change that matches your test result, then re-test. Do not reset credentials and permissions at the same time; you will not know which change fixed it.

1. **Network or firewall fault:** open port 445 inbound on the server for the client subnet only, then re-run `Test-NetConnection`.
2. **Stale session or stored credential:** delete the specific entry with `cmdkey /delete:fileserver01` and `net use \\fileserver01\share /delete`, then reconnect once.
3. **Permission mismatch:** grant the account at least Read on the share (`Grant-SmbShareAccess`) and Modify on the NTFS folder (`icacls`). Share and NTFS permissions are both evaluated; the most restrictive wins.
4. **Discovery fault:** set the network profile to Private and start the discovery services listed above.
5. **Name resolution fault:** add a DNS A record for the server or use the IP temporarily to confirm the diagnosis.

### Verification pass condition

Access is verified when all of these are true from the client:

- `Test-NetConnection fileserver01 -Port 445` returns `TcpTestSucceeded : True`.
- `net use \\fileserver01\share` connects without a prompt when the user's logon credentials are valid.
- `dir \\fileserver01\share` lists the expected files.
- Explorer shows the share after a refresh (F5) and after signing out and back in.

If any condition fails, stop and re-run the direct SMB test rather than changing more settings.

### Backup and rollback

Before editing permissions or firewall rules, record the current state:

```powershell
Get-SmbShareAccess -Name "share" | Export-Csv C:\temp\share-access-before.csv -NoTypeInformation
icacls "D:\Shares\share" /save C:\temp\ntfs-before.txt
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" | Export-Csv C:\temp\fw-before.csv -NoTypeInformation
```

To roll back, restore the saved ACLs with `icacls "D:\Shares" /restore C:\temp\ntfs-before.txt` and re-apply the exported share access entries. Keep the CSV files until the user confirms access works for a full business day.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## FAQ

### Why does the share appear by IP address but not by server name?

Name resolution is failing. The SMB service and permissions are likely fine. Run `nslookup fileserver01` from the client; if it returns the wrong address or nothing, fix DNS or add a hosts entry as a temporary test. Once the name resolves to the correct IP, Explorer will show the share normally.

### Why does Windows keep prompting for credentials on a share I can already access?

A stored credential in Credential Manager is overriding your current logon, or a stale SMB session is still open under a different account. Run `cmdkey /list` and `net use`, delete the conflicting entry, and reconnect once. If the prompt returns after a reboot, check for a logon script or scheduled task that maps the drive with old credentials.

### Can a share be missing because SMB1 is disabled?

Yes. Windows 10 and 11 disable SMB1 by default, and older NAS devices or printers that only support SMB1 will not appear. Confirm the device's supported protocol before changing anything; enabling SMB1 weakens security and should be a deliberate, scoped decision rather than a troubleshooting shortcut.

### How do I know whether the problem is the share or my account?

Test with `net use \\server\share /user:DOMAIN\account *` from a clean session. If that succeeds, the share and account are fine and the fault is in Explorer, discovery, or stored credentials. If it fails with error 5 or 1326, the problem is permissions or authentication. For access-denied cases where the account is correct, see [SMB Share Access Denied: When the Correct Account Is Rejected](/guides/windows-network-share-help-smb-share-access-denied-1794646006-2/).

## When to escalate

If direct SMB tests pass but the share still disappears intermittently across multiple clients, the issue is likely environmental: VLAN routing, a firewall between subnets, or a domain controller replication delay. Collect the command output above before involving anyone else. For multi-site or mixed-vendor environments, the [diagnostic kit](/diagnostic-kit/) provides a structured capture set. If you need help interpreting the results, you can [request a review](/#consult) with the outputs attached.
