---
title: "Network Drive Disconnected After Reboot: Diagnose the Missing Mapped Drive"
description: "Troubleshoot a mapped drive that disappears after restarting Windows. Follow step-by-step checks to diagnose and restore the persistent connection."
seo_title: "Network Drive Disconnected After Reboot: Diagnose the Missing Mapped Drive"
seo_description: "Troubleshoot a mapped drive that disappears after restarting Windows. Follow step-by-step checks to diagnose and restore the persistent connection."
keywords:
  - "network drive disconnected after reboot"
date: 2026-12-06T09:14:47+08:00
publishDate: 2026-12-06T09:14:47+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You mapped a shared folder from another LAN PC, but after rebooting Windows the drive letter is gone and you need to reconnect manually each time.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Check the Reconnect Setting on the Mapped Drive

Open File Explorer, right-click the missing mapped drive (if still listed) and choose Properties. If the drive is not listed, open Command Prompt and run `net use` to see current mappings. Look for the drive letter and its status. If it shows Disconnected or Unavailable, the mapping exists but the connection failed. Next, in the same Properties window, confirm that Reconnect at sign-in is checked. If it is unchecked, Windows will not restore the drive after reboot. Check it and click Apply. If the drive is missing entirely from `net use`, the mapping was not saved persistently.

## Verify the Share Is Reachable Before Login

A common cause is that the network share is not available when Windows tries to reconnect during sign-in. Test by opening Command Prompt and running `ping <server-ip>`. If the ping fails right after reboot, the remote PC or network may not be ready yet. Also run `net view \\<server-ip>` to confirm the share is visible. If these fail, the issue is network timing, not the mapping itself. This is the point where a **network drive disconnected after reboot** needs a controlled diagnosis rather than repeated manual reconnects.

## Verification Test

Reconnect the drive manually with `net use Z: \\<server-ip>\<share> /persistent:yes`, then reboot. After sign-in, open Command Prompt and run `net use`. The drive should appear as OK and be accessible in File Explorer.

## Rollback Note

If the drive still disappears, remove the mapping with `net use Z: /delete` and recreate it while logged in with the same account. Keep a note of the original path so you can restore it if needed. For deeper help, [ask for help](/#consult).
