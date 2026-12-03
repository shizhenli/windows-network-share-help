---
title: "Network Drive Disconnected After Reboot: Restore the Mapped Drive"
description: "A mapped drive disappears after a restart. Follow these steps to diagnose and restore the persistent connection, including a verification test and rollback note."
seo_title: "Network Drive Disconnected After Reboot: Fix the Mapped Drive"
seo_description: "A mapped drive disappears after a restart. Follow these steps to diagnose and restore the persistent connection, including a verification test and rollback note."
keywords:
  - "network drive disconnected after reboot"
date: 2026-12-03T09:14:19+08:00
publishDate: 2026-12-03T09:14:19+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You mapped a shared folder from another Windows PC, but after restarting your computer, the drive letter is missing and the **network drive disconnected after reboot** issue leaves you without access to your files.

## Check the Drive Mapping and Reconnect

Open File Explorer and look under This PC. If the drive letter is absent, open Command Prompt and run `net use`. This lists all current mappings. If your drive appears with a status of Unavailable, the connection was not restored. If it does not appear at all, the mapping was not saved persistently.

Next, run `net use Z: \\ServerName\ShareName /persistent:yes`, replacing Z: and the path with your actual drive letter and share path. The result should say The command completed successfully. If you receive System error 53, the share path is wrong or the remote PC is offline. If you receive System error 67, the network name cannot be found, so check that both PCs are on the same network and the remote PC is powered on.

## Verify the Fix

Restart your computer. After signing in, open File Explorer and confirm the mapped drive is present and accessible. Double-click it and open a test file. If the drive reconnects, the persistent mapping is working.

## Rollback Note

If the drive still disappears, run `net use Z: /delete` to remove the mapping, then recreate it using the full path with the remote PC's IP address instead of its name, for example `\\192.168.1.10\ShareName`. This avoids name resolution issues. If the problem persists,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) for a guided diagnosis.
