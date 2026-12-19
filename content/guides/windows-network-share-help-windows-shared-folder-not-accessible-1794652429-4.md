---
title: "Shared Folder Not Visible on the Network: Find the Missing Share"
description: "Trace why a Windows shared folder is invisible to another PC: check discovery, SMB services, share scope, and firewall, then verify and roll back safely."
seo_title: "Shared Folder Not Visible on Network: Diagnose the Missing Share"
seo_description: "Trace why a Windows shared folder is invisible to another PC: check discovery, SMB services, share scope, and firewall, then verify and roll back safely."
keywords:
  - "windows shared folder not accessible"
date: "2026-11-15T19:17:45+08:00"
publishDate: "2026-11-15T19:17:45+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

A shared folder that exists on the host but never appears in File Explorer on the other PC is usually not a permissions problem at all — it is a discovery or publishing problem. The share is either not being advertised on the network, or the client is looking in the wrong place (wrong network profile, wrong workgroup, or a cached browse list). Confirm the share exists locally first, then work outward to discovery and firewall.

If the folder is visible but access is refused, this is the wrong guide — start with [SMB Share Access Denied: When the Correct Account Is Rejected](/guides/windows-network-share-help-smb-share-access-denied-1794646006-2/) instead. This page covers the case where **windows shared folder not accessible** because the share never shows up in the browse list at all.

## Quick triage: match the signal to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `\\hostname` opens but the folder is absent from the list | Share not created, or hidden with `$` suffix | `net share` on the host |
| Entire host missing from Network in Explorer | Network discovery off, or different network profile | `Get-NetConnectionProfile` on both PCs |
| Host visible, share missing only on one client | Stale browse cache or SMB1-only client | `net view \\hostname` from that client |
| Share visible but times out on open | Firewall blocking SMB, or wrong subnet/VLAN | `Test-NetConnection -Port 445` |
| Works by IP, fails by name | Name resolution (LLMNR/mDNS/DNS) | `ping hostname` and `nslookup hostname` |

## Step 1: Confirm the share actually exists on the host

Run this on the machine holding the folder, in an elevated Command Prompt or PowerShell. Do not skip it — a surprising number of "missing share" reports turn out to be a share that was never created, or one created with a trailing `$` that hides it from browsing.

```powershell
net share
Get-SmbShare | Format-Table Name, Path, Description
Get-SmbShareAccess -Name "SharedFolder"
```

What to look for:

- The share name appears in `Get-SmbShare` with the correct `Path`.
- The name does not end in `$` (a `$` suffix makes it hidden from the browse list; it is still reachable by explicit `\\host\share$` path).
- `Get-SmbShareAccess` shows at least one account with `Allow` — an empty ACL means the share exists but nobody can enumerate it.

If the share is missing entirely, recreate it:

```powershell
New-SmbShare -Name "SharedFolder" -Path "D:\SharedFolder" -FullAccess "Authenticated Users"
```

Adjust the access argument to your actual requirement; `Authenticated Users` is a starting point for testing, not a recommendation for production.

## Step 2: Check that the host is advertising itself

A share can exist and still be invisible because the host is not discoverable. On the host, verify the network profile and the discovery services:

```powershell
Get-NetConnectionProfile | Select-Object Name, NetworkCategory
Get-Service fdPHost, FDResPub, SSDPSRV, upnphost | Select-Object Name, Status
```

`NetworkCategory` should be `Private` for a trusted LAN. If it reads `Public`, Windows firewall rules for file and printer sharing are typically disabled, and discovery broadcasts are suppressed. Change it in Settings > Network & internet > Ethernet (or Wi-Fi) > the connection > Network profile type, or with:

```powershell
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```

`FDResPub` (Function Discovery Resource Publication) is the service that publishes the machine to the browse list. If it is stopped, start it and set it to Automatic:

```powershell
Set-Service FDResPub -StartupType Automatic
Start-Service FDResPub
```

Also confirm the SMB server service is running and that the server is listening:

```powershell
Get-Service LanmanServer
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

SMB2 should be enabled. SMB1 is not required for modern clients and should stay disabled unless you have a documented legacy dependency.

## Step 3: Test from the client, not from the host

Most "invisible share" confusion comes from testing on the wrong machine. From the client PC:

```powershell
Test-NetConnection -ComputerName HOSTNAME -Port 445
net view \\HOSTNAME
net use \\HOSTNAME\SharedFolder
```

Interpretation:

- `TcpTestSucceeded : True` on port 445 means the SMB service is reachable. If it is `False`, the problem is firewall, routing, or the host being on a different subnet — not discovery.
- `net view` returning error 53 (network path not found) points to name resolution or discovery. Error 5 (access denied) points to credentials, which is a different guide.
- `net use` succeeding by IP but failing by hostname isolates the fault to name resolution.

If the client is on a different subnet or VLAN, broadcast-based discovery will not cross the boundary. In that case, browse lists are unreliable by design and you should connect by explicit UNC path or map a drive. The [mapped drive guide](/guides/windows-network-share-help-network-drive-disconnected-after-reboo-1794652433-5/) covers making that connection persistent.

## Step 4: Firewall and scope checks on the host

If port 445 is blocked, no amount of discovery configuration will help. Confirm the inbound rules:

```powershell
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" |
  Select-Object DisplayName, Enabled, Profile, Direction
```

Rules should be `Enabled` and cover the `Private` profile. If the host sits on a domain network, confirm the `Domain` profile rules are also enabled. For a quick isolation test, temporarily allow the rule group on the private profile only:

```powershell
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing" -Profile Private
```

Do not disable the firewall entirely as a diagnostic step on a production host; enable the specific rule group instead so you can roll back cleanly.

## Step 5: Clear the client's stale browse cache

Windows caches network browse results, and a stale cache will hide a share that is genuinely published. On the client:

```cmd
net use * /delete /y
ipconfig /flushdns
```

Then restart the Workstation service (`LanmanWorkstation`) or simply reboot the client. Reopen File Explorer and navigate directly to `\\HOSTNAME` rather than relying on the Network node, which is the least reliable view.

## Verification pass condition

Treat the repair as complete only when all of the following are true from the client:

1. `Test-NetConnection -ComputerName HOSTNAME -Port 445` returns `TcpTestSucceeded : True`.
2. `net view \\HOSTNAME` lists the share name without error.
3. Opening `\\HOSTNAME\SharedFolder` in File Explorer shows the folder contents (or prompts for credentials, which is expected and handled elsewhere).
4. The share remains visible after a client reboot, confirming the fix is persistent rather than a cached state.

If the folder is reachable by IP but not by name, the remaining fault is name resolution — check DNS suffix search lists and confirm the host registers in DNS or that LLMNR is enabled on both ends.

## Backup and rollback

Before changing share definitions or firewall rules, capture the current state so you can restore it:

```powershell
Get-SmbShare | Export-Csv C:\Temp\smbshares-before.csv -NoTypeInformation
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" |
  Select-Object DisplayName, Enabled, Profile |
  Export-Csv C:\Temp\fw-before.csv -NoTypeInformation
```

Rollback steps, in order:

- If you created a share for testing, remove it: `Remove-SmbShare -Name "SharedFolder" -Force` (this removes the share definition only; the underlying folder and its files are untouched).
- If you changed the network profile, set it back: `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Public`.
- If you enabled firewall rules, disable the same group on the same profile: `Disable-NetFirewallRule -DisplayGroup "File and Printer Sharing" -Profile Private`.
- If you started `FDResPub`, stop it and return it to Manual if that was its previous state.

Never delete the underlying folder as part of a rollback — removing a share definition does not delete data, but deleting the folder does.

## When the environment is more complex

Workgroup discovery behaves poorly across VLANs, VPNs, and multi-subnet LANs, and no amount of service tweaking will make broadcast browsing reliable there. If you are dealing with routed subnets, a domain, or several sites, the [diagnostic kit](/diagnostic-kit/) provides a structured collection of the SMB, firewall, and name-resolution state needed to pinpoint the break. For a one-off review of a stubborn environment, you can also [book a short consult](/#consult) rather than guessing at configuration changes.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## FAQ

### Why does the share appear on one PC but not another?

Discovery is per-client. The PC that cannot see the share usually has a stale browse cache, is on a different network profile, or sits on a subnet where broadcast discovery does not reach the host. Test with `net view \\HOSTNAME` from the failing client; if that fails while the host is reachable on port 445, the fault is discovery or name resolution on that client, not the share itself.

### Does a hidden share with a $ suffix explain a missing folder?

Yes. A share named `SharedFolder$` is intentionally excluded from the browse list but remains reachable by explicit path `\\HOSTNAME\SharedFolder$`. Check `Get-SmbShare` on the host for a trailing `$` before assuming discovery is broken.

### Why can I reach the share by IP address but not by computer name?

That pattern isolates the problem to name resolution. The SMB service and firewall are working; the client simply cannot resolve the hostname. Check DNS registration, the DNS suffix search list, and whether LLMNR is enabled on both machines. Connecting by IP is a valid workaround but not a fix.

### Do I need to enable SMB1 to make shares visible?

No. Modern Windows clients discover and connect over SMB2 and SMB3. Enabling SMB1 to fix a visibility problem is a common but misguided step that weakens security; only enable it if a specific legacy device requires it and you have documented that dependency. If credentials are being rejected rather than the share being invisible, see [Windows Share Rejects Correct Credentials: Test SMB Directly to Isolate the Cause](/guides/windows-network-share-help-windows-share-not-showing-or-asking-fo-1794652418-2/).
