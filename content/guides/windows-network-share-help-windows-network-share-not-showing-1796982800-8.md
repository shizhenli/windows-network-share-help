---
title: "Windows Network Share Not Showing: Why the Other PC Can't See Your Shared Folder"
description: "The other PC can't see your shared folder in Explorer or by UNC path. Follow these checks to confirm the share, SMB, and network discovery are working."
seo_title: "Windows Network Share Not Showing: Fix the Invisible Shared Folder"
seo_description: "The other PC can't see your shared folder in Explorer or by UNC path. Follow these checks to confirm the share, SMB, and network discovery are working."
keywords:
  - "windows network share not showing"
date: 2026-12-15T11:14:06+08:00
publishDate: 2026-12-15T11:14:06+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

**windows network share not showing**. You shared a folder on one Windows PC, but the other LAN computer cannot see it in Explorer or reach it by UNC path.

## Confirm the Share Exists on the Host PC

On the PC hosting the folder, open Command Prompt and run `net share`. Look for your folder name in the list. If it is missing, the folder was never actually shared, or the share was removed. Re-share it from the folder's Properties > Sharing tab. If it appears, note the exact share name and the local path shown.

## Test the Share Locally First

Still on the host, run `\\localhost\YourShareName` in File Explorer. If this fails, the problem is on the host, not the network. Check that the Server (LanmanServer) service is running via `services.msc`. If it is stopped, start it and set it to Automatic.

## Test SMB from the Other PC

On the second computer, open Command Prompt and run `net use \\HostIP\YourShareName`. Replace HostIP with the host's IPv4 address from `ipconfig`. A successful connection returns no error. Error 53 means the name or IP is unreachable; error 67 means the share name is wrong. This isolates whether the issue is name resolution or the share itself.

## Check Network Discovery and Firewall

If the UNC test works but Explorer shows nothing, network discovery is likely off. In Settings > Network & Internet > Advanced network settings, turn on network discovery and file sharing for the Private profile. Also confirm File and Printer Sharing (SMB-In) is allowed in Windows Defender Firewall.

## Verification Test

From the second PC, open File Explorer and type `\\HostIP\YourShareName` directly. If the folder opens, the share is reachable and only discovery was failing. If you changed firewall or discovery settings and access breaks, revert those changes and retest the UNC path.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the share is still invisible after these checks, [Ask for help](/#consult) with the exact error from the `net use` test.
