---
title: "Shared Folder Not Visible on Another PC: Check the Share and Network Path"
description: "When another PC cannot see your Windows shared folder in Explorer or by UNC path, use these targeted checks to isolate the share and restore visibility."
seo_title: "Windows Shared Folder Not Accessible: Fix Invisible Share on LAN"
seo_description: "When another PC cannot see your Windows shared folder in Explorer or by UNC path, use these targeted checks to isolate the share and restore visibility."
keywords:
  - "windows shared folder not accessible"
date: 2026-12-13T09:14:58+08:00
publishDate: 2026-12-13T09:14:58+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You've shared a folder on your Windows PC, but the other computer on the LAN cannot see it in Explorer or reach it by UNC path. This is a common **windows shared folder not accessible** symptom, and it usually comes down to the share itself or the network path. Let's isolate it.

## Confirm the share exists on the host

On the PC hosting the folder, open Command Prompt and run:

`net share`

Look for your folder name in the list. If it is missing, the folder was never actually shared or the share was removed. Re-create it via right-click > Properties > Sharing > Advanced Sharing, and note the exact share name. If it appears, copy the share name exactly, including spaces.

## Test the UNC path directly

On the other PC, press Win+R and type:

`\\HOSTNAME\ShareName`

Use the host's computer name first. If you get "Windows cannot access" or a network path error, the name resolution or SMB connection is failing. Try the host's IPv4 address instead: `\\192.168.1.50\ShareName`. If the IP works but the name does not, the issue is name resolution, not the share.

## Check network profile and sharing settings

On the host, open Settings > Network & Internet > Ethernet (or Wi-Fi). The network profile must be Private, not Public. On a Public profile, file sharing is blocked by default. Also open Control Panel > Network and Sharing Center > Advanced sharing settings and confirm Turn on file and printer sharing is enabled for the current profile.

## Verification test

From the other PC, run `net view \\HOSTNAME` in Command Prompt. A list of shares means visibility is restored. An error means SMB or firewall is still blocking.

## Rollback note

If you changed the network profile to Private and sharing still fails, set it back to Public to restore your previous security posture before continuing diagnosis.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If these checks don't resolve it, [ask for help](/#consult) with the exact error text.
