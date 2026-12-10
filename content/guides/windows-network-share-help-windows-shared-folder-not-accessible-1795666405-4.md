---
title: "Windows Shared Folder Not Accessible: When the Other PC Can't See It"
description: "When a Windows shared folder is invisible to another LAN PC, use these targeted checks to isolate the cause and restore visibility without guesswork."
seo_title: "Windows Shared Folder Not Accessible: Fix Invisible Share"
seo_description: "When a Windows shared folder is invisible to another LAN PC, use these targeted checks to isolate the cause and restore visibility without guesswork."
keywords:
  - "windows shared folder not accessible"
date: 2026-12-10T09:10:51+08:00
publishDate: 2026-12-10T09:10:51+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You've shared a folder on one Windows PC, but the other computer can't see it in Explorer or by UNC path, and you're stuck before any controlled diagnosis. Let's walk through the most common reason this happens and fix it step by step.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Check the share actually exists on the host
On the PC sharing the folder, open Command Prompt and run `net share`. Look for your folder name in the list. If it's missing, the share was never created or was removed. Recreate it via right-click > Properties > Sharing > Advanced Sharing. If it's listed, note the exact share name—spaces and special characters can break UNC paths.

## Confirm the share is reachable by IP
On the other PC, open Command Prompt and run `ping <host-ip>`. If ping fails, the issue is network-level, not sharing. If ping succeeds, run `net view \\<host-ip>`. A "System error 53" means the share isn't published or firewall is blocking SMB. A "System error 5" points to permissions. If `net view` lists the share, the problem is Explorer's network discovery, not the share itself.

## Verify SMB and firewall on the host
On the host, ensure "File and Printer Sharing (SMB-In)" is allowed in Windows Defender Firewall for the current network profile. Also confirm the Server service is running (`services.msc` > Server). If the other PC still can't see the share, temporarily disable the firewall on the host and retest—if it appears, re-enable and add the correct inbound rule.

## Verification test
From the other PC, press Win+R and type `\\<host-ip>\<sharename>`. If the folder opens, visibility is restored. If it fails, note the exact error code and match it to the checks above.

## Rollback note
If you changed firewall rules or share permissions, document the original settings first. To roll back, re-enable the previous rules and restore the original share permissions via Advanced Sharing.

If these steps don't resolve your **windows shared folder not accessible** issue, [ask for help](/#consult) with the exact error code and `net share` output.
