---
title: "Windows Network Share Not Showing: Fix the Invisible Share on the Other PC"
description: "Step-by-step fix when a Windows shared folder is invisible to another LAN PC in Explorer or by UNC path, with exact checks and a verification test."
seo_title: "Windows Network Share Not Showing: Fix the Invisible Share on the Other PC"
seo_description: "Step-by-step fix when a Windows shared folder is invisible to another LAN PC in Explorer or by UNC path, with exact checks and a verification test."
keywords:
  - "windows network share not showing"
date: 2026-12-18T09:15:04+08:00
publishDate: 2026-12-18T09:15:04+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You shared a folder on one Windows PC, but the other computer on the same LAN cannot see it in Explorer or by UNC path.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Confirm the share exists on the host
On the PC that owns the folder, open Command Prompt and run `net share`. Look for your folder name in the output. If it is missing, the folder was not actually shared; re-share it from Properties > Sharing. If it appears, note the exact share name, including spaces.

## Test the UNC path directly from the other PC
On the second computer, press Win+R, type `\\HOSTNAME\ShareName`, and press Enter. Replace HOSTNAME with the host's computer name and ShareName with the exact name from `net share`. If this opens the folder, the share is reachable and the problem is discovery in Explorer, not the share itself. If you get error 0x80070035, the host name is not resolving; try `\\IPADDRESS\ShareName` instead. If the IP path works but the name does not, name resolution is the fault.

## Check network profile and discovery
On the host, open Settings > Network & Internet and confirm the active connection is set to Private, not Public. On both PCs, turn on Network discovery and File and printer sharing in Control Panel > Network and Sharing Center > Advanced sharing settings. Then retest the UNC path. This is the most common reason a **windows network share not showing** in Explorer while the share itself is healthy.

## Verification test
From the second PC, run `net view \\HOSTNAME` in Command Prompt. A list containing your share name confirms discovery and sharing are working. Then open Explorer and check Network.

## Rollback note
If changes make things worse, set the network profile back to its previous state and re-enable only the discovery options you changed. Record the original values first.

If the UNC path still fails after these checks, [Ask for help](/#consult) with the exact error code.
