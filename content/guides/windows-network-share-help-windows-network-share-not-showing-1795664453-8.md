---
title: "Why the Other PC Can't See Your Shared Folder (and How to Fix It)"
description: "The other PC can't see your shared folder in Explorer or by UNC path. Follow these checks to diagnose and restore visibility, with a verification test and rollback note."
seo_title: "Windows Network Share Not Showing: Fix Invisible Shared Folder on LAN"
seo_description: "The other PC can't see your shared folder in Explorer or by UNC path. Follow these checks to diagnose and restore visibility, with a verification test and rollback note."
keywords:
  - "windows network share not showing"
date: 2026-11-30T11:13:50+08:00
publishDate: 2026-11-30T11:13:50+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You shared a folder on one Windows PC, but the other computer on the same LAN cannot see it in Explorer or by UNC path.

## Check Network Discovery and Sharing
Open Control Panel > Network and Sharing Center > Advanced sharing settings. Under Private, confirm Network discovery and File and printer sharing are both on. If either is off, turn it on and save changes. Then ask the other PC to refresh Explorer. If the share appears, discovery was the blocker; if not, continue.

## Test the UNC Path Directly
On the other PC, press Win+R, type \\\\<hostname>\\\\<sharename> (use the exact share name), and press Enter. Interpret the result:
- Access denied: the share exists but permissions are wrong.
- Path not found: the share name or host is wrong, or SMB is blocked.
- Prompt for credentials: the share is reachable; authentication is the issue.

## Verify SMB and Firewall
On the sharing PC, run `Get-SmbShare` in PowerShell. The folder must appear. If it does, the share exists. Next, check Windows Defender Firewall > Allow an app, and ensure File and Printer Sharing is enabled for Private networks. A blocked firewall often makes a share invisible while leaving the host reachable.

## Verification Test
From the other PC, run `net view \\\\<hostname>` in Command Prompt. A list of shares confirms visibility. Then open the UNC path again. If it opens, the fix is complete.

## Rollback Note
If a change breaks access, reverse only the last setting you altered, then retest. Do not disable the firewall entirely; re-enable sharing rules instead.

If the **windows network share not showing** issue persists after these checks,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with your exact error text.
