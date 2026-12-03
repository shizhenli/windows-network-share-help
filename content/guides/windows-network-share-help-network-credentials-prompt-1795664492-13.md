---
title: "Network Credentials Prompt: Fix the Rejected Correct Account on a LAN Share"
description: "Stuck at the network credentials prompt with the correct account rejected? Follow these focused checks to diagnose the share login failure and restore access."
seo_title: "Network Credentials Prompt: Fix the Rejected Correct Account on a LAN Share"
seo_description: "Stuck at the network credentials prompt with the correct account rejected? Follow these focused checks to diagnose the share login failure and restore access."
keywords:
  - "network credentials prompt"
date: 2026-12-02T09:14:19+08:00
publishDate: 2026-12-02T09:14:19+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another LAN PC, type the correct account, and Windows rejects it at the **network credentials prompt**.

## Confirm the Account Format and Source

First, check exactly what you are typing. On the sharing PC, run `whoami` in Command Prompt to see the account format (for example, `PCNAME\username` or `MicrosoftAccount\email`). On the client PC, enter the username in that same format, not just the short name. If the sharing PC uses a Microsoft account, the local username may not work; try the email address associated with it. Result interpretation: if `whoami` returns a name with a backslash, that full string is what the client must send.

## Clear Stored Credentials on the Client

Stale saved credentials often override what you type. Open Credential Manager, select Windows Credentials, and remove any entry matching the sharing PC's name or IP. Then reopen the share and enter the credentials again. If the prompt reappears immediately, the client is not retaining the session, which points to a mismatch rather than a wrong password.

## Check Share and NTFS Permissions

On the sharing PC, right-click the folder, open Properties, and review Sharing and Security. Confirm the account you are using is listed with at least Read access in both places. Result interpretation: if the account appears in Sharing but not Security, the connection will authenticate and then be denied, which can look like a rejected password.

## Verification Test

From the client PC, open Command Prompt and run `net use \\SHARING-PC\ShareName /user:PCNAME\username`. If it connects, the GUI prompt was the problem; if it returns system error 5, permissions or account format are still wrong.

## Rollback Note

If a change makes things worse, re-add the removed Credential Manager entry and restore the previous permission entries before continuing.

If the rejection persists after these checks, [ask for help](/#consult) with the exact error text and account format.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")
