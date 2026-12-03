---
title: "Shared Folder Invisible to Another PC: Check the Share and Network Path"
description: "A shared folder is invisible to another PC on the LAN. Follow these checks to confirm the share exists, the network path is correct, and access is restored."
seo_title: "Shared Folder Invisible to Another PC: Check the Share and Network Path"
seo_description: "A shared folder is invisible to another PC on the LAN. Follow these checks to confirm the share exists, the network path is correct, and access is restored."
keywords:
  - "windows shared folder not accessible"
date: 2026-12-02T11:13:44+08:00
publishDate: 2026-12-02T11:13:44+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You shared a folder on one Windows PC, but the other computer cannot see it in File Explorer or by UNC path, and you are stuck before any controlled diagnosis.

## Confirm the share exists on the host

On the PC that owns the folder, open Command Prompt and run `net share`. Look for the share name in the list. If it is missing, the folder was not actually shared. Re-create the share from the folder's Properties > Sharing tab, then run `net share` again. If the name appears, note the exact spelling and path. A typo in the UNC path is a common reason the other PC sees nothing.

## Test the UNC path directly

On the other PC, press Win+R and type `\\HOSTNAME\SHARENAME`, using the exact share name from `net share`. Press Enter. If you get an error such as "Windows cannot access" or "network path was not found," the problem is name resolution or connectivity, not folder permissions. If the folder opens, the share is reachable and the issue is only in Explorer's network view. This is a key branch in diagnosing a **windows shared folder not accessible** situation.

## Check name resolution and connectivity

On the other PC, run `ping HOSTNAME`. If it fails, try `ping` with the host's IP address. If the IP responds but the name does not, use the IP in the UNC path, for example `\\192.168.1.10\SHARENAME`. If neither responds, confirm both PCs are on the same subnet and that the host's network profile is Private.

## Verification test

After correcting the path or share, open the UNC path again from the other PC. The folder should open and list files. Then check Network in File Explorer; the host may take a minute to appear.

## Rollback note

If you changed the share name or permissions and access worsens, restore the previous share settings from the folder's Sharing tab and re-test the original UNC path before making further changes. For guided diagnosis, [ask for help](/#consult).

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")
