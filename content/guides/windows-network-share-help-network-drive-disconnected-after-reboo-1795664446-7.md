---
title: "Mapped Drive Gone After Restart: Diagnose the Disconnect Before Reconnecting"
description: "A mapped drive disappears after a restart. Follow these checks to diagnose why the network drive disconnected after reboot and restore the persistent connection."
seo_title: "Network Drive Disconnected After Reboot: Fix the Missing Mapped Drive"
seo_description: "A mapped drive disappears after a restart. Follow these checks to diagnose why the network drive disconnected after reboot and restore the persistent connection."
keywords:
  - "network drive disconnected after reboot"
date: 2026-11-30T09:13:48+08:00
publishDate: 2026-11-30T09:13:48+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You restart your PC and the mapped drive to the shared folder is missing from File Explorer. Before you reconnect it, run these checks to find out why the **network drive disconnected after reboot**.

## Check the mapped drive's persistence

Open Command Prompt and run `net use`. If the drive letter is absent, it was not saved for this session. If it appears with a status like Unavailable, the mapping exists but cannot reach the share. Note the exact status; it tells you whether the problem is the mapping or the connection.

## Confirm the share is reachable

From the same PC, run `ping <server-name>` and then `net view \\<server-name>`. A successful ping but failed net view points to SMB or credential issues, not the network. If both fail, the other LAN PC or its share is offline.

## Inspect credential persistence

Open Credential Manager and look under Windows Credentials for the server name. If the saved entry is missing or outdated, Windows cannot reconnect at logon. Remove any stale entry, then remap the drive with Reconnect at sign-in checked. If the share requires different credentials, enter them when prompted and save them.

## Verification test

After remapping, sign out and sign back in, then restart once. Run `net use` again. The drive should appear as Available with no error. Open it and create a test folder to confirm write access.

## Rollback note

If the drive still drops, run `net use Z: /delete` and remap without the persistent flag to isolate whether the saved mapping itself is corrupt. Keep a note of the original path so you can restore it.

If these steps do not hold the mapping,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with the exact `net use` output.
