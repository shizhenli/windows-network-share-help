---
title: "Windows Network Share Not Showing: Fix the Invisible Shared Folder on the Other PC"
description: "When a shared folder is invisible to another PC on the LAN, use these targeted checks to confirm the share, firewall, and network discovery settings before changing anything."
seo_title: "Windows Network Share Not Showing: Fix Invisible Shared Folder"
seo_description: "When a shared folder is invisible to another PC on the LAN, use these targeted checks to confirm the share, firewall, and network discovery settings before changing anything."
keywords:
  - "windows network share not showing"
date: 2026-12-13T11:14:05+08:00
publishDate: 2026-12-13T11:14:05+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You shared a folder on one Windows PC, but the other computer cannot see it in File Explorer or by UNC path.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Confirm the share exists on the host PC
On the PC that owns the folder, open Command Prompt and run `net share`. Look for the share name you created. If it is missing, the folder was not actually shared; re-create the share and note the exact share name. If it appears, continue.

## Test the UNC path directly from the other PC
On the other computer, press Win+R and type `\\HOST-PC\ShareName`, replacing HOST-PC with the host's computer name and ShareName with the exact share name. Press Enter.

Interpret the result:
- If the folder opens, the share is reachable and the problem is only browsing/discovery. Restart File Explorer and check Network discovery.
- If you get "Windows cannot access" with error 0x80070035, the host name is not resolving or SMB is blocked. Try the host's IPv4 address instead: `\\192.168.1.50\ShareName`.
- If you get "Access is denied," the share is visible but permissions are wrong. This is a separate permission issue, not invisibility.

## Check the firewall and network profile
On the host PC, open Windows Defender Firewall and confirm File and Printer Sharing is allowed on the active network profile. Also verify the network is set to Private, not Public. On a Public profile, Windows blocks discovery and sharing by default.

## Verification test
From the other PC, run `ping HOST-PC`. A reply confirms name resolution. Then run `net view \\HOST-PC`. If the share appears in that list, the **windows network share not showing** symptom is resolved for UNC access.

## Rollback note
If you changed the network profile or firewall rule and access worsens, revert those settings exactly as they were. Do not disable the firewall entirely.

If the share still does not appear after these checks, [ask for help](/#consult).
