---
title: "Network Credentials Prompt: When the Correct Account Is Rejected on a LAN Share"
description: "Correct account rejected at the network credentials prompt when opening a LAN share? Follow these checks to isolate stored credentials, SMB signing, and account format."
seo_title: "Network Credentials Prompt Rejects Correct Account: Fix LAN Share Access"
seo_description: "Correct account rejected at the network credentials prompt when opening a LAN share? Follow these checks to isolate stored credentials, SMB signing, and account format."
keywords:
  - "network credentials prompt"
date: 2026-12-15T09:15:00+08:00
publishDate: 2026-12-15T09:15:00+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another LAN PC, type the correct username and password, and Windows immediately returns you to the **network credentials prompt**.

## Confirm the exact rejection

First, note whether the prompt reappears instantly or after a pause. Instant rejection usually means the credential never reached the server. A pause followed by rejection means the server received it and refused it.

On the sharing PC, open Command Prompt and run `net share`. Confirm the share name exists and note the path. Then run `net user` and verify the account name is spelled exactly as Windows knows it, without a domain prefix.

## Test the account format

At the prompt, try the username in three forms: plain `username`, `PCNAME\username`, and `username@PCNAME`. If only one form works, the issue is name resolution, not the password. If all three fail instantly, move to stored credentials.

## Clear stored credentials

On the connecting PC, open Credential Manager and remove any Windows Credentials entries for the sharing PC's name or IP. Reopen the share and enter the credentials fresh. If the prompt now accepts them, a stale saved entry was being replayed.

## Verification test

From the connecting PC, run `net use \\PCNAME\ShareName /user:PCNAME\username *` in Command Prompt. Enter the password when asked. A message that the command completed successfully confirms the account and share are valid. If it returns System error 5, the rejection is server-side permissions or policy.

## Rollback note

If clearing credentials makes other shares unreachable, re-add the saved entry in Credential Manager using the same PC name and account. Keep a note of the original entry before deleting it.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the direct test still fails with the correct password, the cause is likely SMB signing or a local security policy on the sharing PC. [Ask for help](/#consult) with the exact error text and the results of the `net use` test.
