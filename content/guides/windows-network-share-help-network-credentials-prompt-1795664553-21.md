---
title: "Network Credentials Prompt: When the Correct Account Is Rejected"
description: "Fix the Windows network credentials prompt that rejects the correct account when opening a LAN share. Step-by-step checks, verification test, and rollback note."
seo_title: "Network Credentials Prompt Rejects Correct Account: Fix It"
seo_description: "Fix the Windows network credentials prompt that rejects the correct account when opening a LAN share. Step-by-step checks, verification test, and rollback note."
keywords:
  - "network credentials prompt"
date: 2026-12-05T11:13:51+08:00
publishDate: 2026-12-05T11:13:51+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another LAN PC, type the account you know is correct, and Windows returns you to the same **network credentials prompt** with the password rejected. Before changing anything, confirm the account itself is valid on the PC hosting the share. Sign in locally on that machine with the same username and password. If local sign-in fails, the password is wrong or expired, and the share is behaving correctly; reset it there first. If local sign-in succeeds, the problem is in how the share accepts that identity.

## Check the share's permission entries

On the hosting PC, open the folder's properties, go to Sharing, then Advanced Sharing, then Permissions. Confirm the exact account name appears, not just a group you assume contains it. Next, check the Security tab and confirm the same account has Read or Change access. A name that looks similar but differs by domain prefix, such as a local account versus a Microsoft account, will be rejected even with the right password.

## Check the account format you type

At the prompt, try the host machine name followed by a backslash and the username, for example HOSTPC\username. If the account is local to the host, this removes ambiguity. If it is a Microsoft account, use the full email address instead.

## Verification test

From the client PC, open Command Prompt and run: net use \\HOSTPC\ShareName /user:HOSTPC\username. Enter the password when asked. A message that the command completed successfully means the credential is accepted and the earlier rejection came from a stale stored entry or a mistyped format. An error 1326 means the username or password is still not matching on the host.

## Rollback note

If a change makes things worse, remove any test mapping with: net use \\HOSTPC\ShareName /delete. Then restore the previous permission entries exactly as they were.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the rejection persists after these checks, [ask for help](/#consult).
