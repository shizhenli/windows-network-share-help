---
title: "Shared Folder Not Appearing on the Other PC: Check These Three Things First"
description: "A shared folder is invisible to another LAN PC in Explorer or by UNC path. Follow these practical checks to restore visibility and verify the fix."
seo_title: "Shared Folder Not Appearing on the Other PC: Check These Three Things First"
seo_description: "A shared folder is invisible to another LAN PC in Explorer or by UNC path. Follow these practical checks to restore visibility and verify the fix."
keywords:
  - "windows network share not showing"
date: 2026-12-10T11:08:27+08:00
publishDate: 2026-12-10T11:08:27+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You shared a folder on one Windows PC, but the other computer on the same LAN cannot see it in Explorer or reach it by UNC path.

## Confirm the share exists and is reachable
On the sharing PC, open Command Prompt and run `net share`. The folder should appear with its share name. If it is missing, the share was never created or was removed; recreate it through folder properties. Next, check that File and Printer Sharing is enabled for the active network profile and that the sharing PC's IP is correct by running `ipconfig`.

## Test name resolution and direct IP access
On the other PC, press Win+R and enter `\\<sharing-PC-IP>\<sharename>`. If this opens but `\\<sharing-PC-name>\<sharename>` does not, name resolution is the problem. Try `ping <sharing-PC-name>`; a failure here means DNS or NetBIOS is not resolving the hostname. You can also run `net view \\<sharing-PC-IP>` to list shares. If the list is empty or access is denied, the issue is permissions or the firewall rather than Explorer.

## Check firewall and network profile
On the sharing PC, confirm the active network is set to Private, not Public. In Windows Defender Firewall, ensure File and Printer Sharing is allowed. Temporarily disabling the firewall for a quick test is acceptable, but re-enable it immediately after.

## Verification test
From the other PC, run `net use Z: \\<sharing-PC-IP>\<sharename>` in Command Prompt. A success message confirms the share is reachable and the earlier invisibility was a browsing or discovery issue. If it fails, note the exact error code.

## Rollback note
If you changed firewall rules or network profile settings during testing, restore them to their original state once the share is visible.

If the shared folder is still invisible after these checks, the **windows network share not showing** symptom usually points to a deeper permission or discovery configuration issue.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with the exact error code for a focused diagnosis.
