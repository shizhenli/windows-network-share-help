---
title: "Correct Password Rejected on Windows Share: Diagnose the Credential Cache"
description: "When Windows rejects the correct password for a LAN share, the cached credential is usually stale. Clear it, retest, and restore access without changing server settings."
seo_title: "Windows Share Keeps Asking for Credentials: Fix Rejected Password"
seo_description: "When Windows rejects the correct password for a LAN share, the cached credential is usually stale. Clear it, retest, and restore access without changing server settings."
keywords:
  - "windows share keeps asking for credentials"
date: 2026-12-18T11:14:13+08:00
publishDate: 2026-12-18T11:14:13+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another LAN PC, type the account you know is correct, and Windows rejects it immediately.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Check the stored credential first
On the PC opening the share, open Credential Manager and look under Windows Credentials for the server name or IP. If an entry exists, expand it and note the username. A stale entry saved with an old password or wrong domain format will be sent instead of what you type. Remove only that entry, then reopen the share and enter the credentials again. If the prompt now accepts them, the cache was the cause.

## Confirm the account format
If rejection continues, test the username as SERVERNAME\username rather than a bare name or email-style login. A local account on the sharing PC must be referenced to that PC. If the share still rejects it, the issue is account or permission related, not the prompt itself.

## Verification test
From the same PC, open Command Prompt and run net use \\SERVERNAME\ShareName /user:SERVERNAME\username. Enter the password when asked. A success message confirms the credential works and the Explorer prompt was the problem. An error such as access denied confirms the account lacks share or NTFS permission.

## Rollback note
Before removing any Credential Manager entry, write down its server, username, and persistence setting. If access worsens, recreate the entry with the same values so other shares on that server keep working.

If the correct account is still rejected after these checks, the stored credential or share permission needs closer inspection; [Ask for help](/#consult) before changing server-side settings. This **windows share keeps asking for credentials** pattern is almost always a client-side credential mismatch, so fix that layer first.
