---
title: "Windows Network Share Not Showing? Fix the Invisible Share from Another PC"
description: "Fix the Windows network share not showing when another PC can't see the shared folder in Explorer or by UNC path. Step-by-step checks and a verification test."
seo_title: "Windows Network Share Not Showing: Fix Invisible Share from Another PC"
seo_description: "Fix the Windows network share not showing when another PC can't see the shared folder in Explorer or by UNC path. Step-by-step checks and a verification test."
keywords:
  - "windows network share not showing"
date: 2026-12-06T11:14:03+08:00
publishDate: 2026-12-06T11:14:03+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You've shared a folder on your Windows PC, but the other computer on the LAN can't see it in Explorer or by typing the UNC path—so you're stuck at the "shared folder is invisible to the other PC" step.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Confirm the share exists on the host
On the PC that owns the folder, open Command Prompt and run `net share`. If your folder name appears with its path, the share is created. If it's missing, recreate it: right-click the folder > Properties > Sharing > Advanced Sharing > check "Share this folder" > OK. This rules out a share that was never applied.

## Check the UNC path directly
On the second PC, press Win+R and type `\\HOST-PC\ShareName` (replace with the host's actual name and share name). If you get "Windows cannot access," note the error code. Error 0x80070035 means the name isn't resolving; use the host's IPv4 address instead: `\\192.168.1.50\ShareName`. If the IP works but the name doesn't, the problem is name resolution, not the share itself.

## Verify network profile and discovery
On the host, go to Settings > Network & Internet > Ethernet (or Wi-Fi) and confirm the profile is Private. On Public, discovery and sharing are blocked. Then open Control Panel > Network and Sharing Center > Advanced sharing settings and turn on network discovery and file and printer sharing for the Private profile. This is the most common reason a **windows network share not showing** in the other PC's Explorer.

## Verification test
From the second PC, run `net view \\HOST-PC` in Command Prompt. A list of shares means discovery now works; an error means the host is still blocking it. Then open Explorer and check Network.

## Rollback note
If changes make things worse, set the network profile back to its previous state and re-enable any firewall rule you disabled. If the share still won't appear, [ask for help](/#consult) with the exact error code.
