---
title: "Windows Network Share Not Showing: Is the Share Actually Published?"
description: "When a shared folder is invisible to another PC, verify the share is actually published and reachable before changing permissions or network profiles."
seo_title: "Windows Network Share Not Showing: Check Share Publishing"
seo_description: "When a shared folder is invisible to another PC, verify the share is actually published and reachable before changing permissions or network profiles."
keywords:
  - "windows network share not showing"
date: 2026-12-03T11:14:16+08:00
publishDate: 2026-12-03T11:14:16+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You shared a folder on one Windows PC, but the other computer cannot see it in File Explorer or reach it by UNC path.

## Confirm the share exists on the host

On the PC that owns the folder, open Command Prompt and run `net share`. Look for the exact share name you expect. If it is missing, the folder was shared with a name you did not intend, or the share was removed. Recreate it with `net share ShareName=C:\Path\/grant:Everyone,read` and test again. If the name appears but the path looks wrong, remove and recreate the share rather than editing permissions blindly.

## Test the UNC path directly

On the second PC, press Win+R and type `\\HostPCName\ShareName`, then Enter. If you get a credentials or access error, the share is published and the problem is permissions or authentication. If you get "Windows cannot access" or a network path error, the share is not reachable and **windows network share not showing** is a publishing or connectivity issue, not a file permission issue.

## Check the share is not hidden or scoped

Run `net share ShareName` on the host. Confirm the share is not marked hidden with a trailing dollar sign. Also check that the share is not limited to a specific user account that the second PC is not using. If the share name ends in `$`, it will not appear in Explorer browsing even when reachable by UNC path.

## Verification test

From the second PC, run `net view \\HostPCName` in Command Prompt. A successful list that includes the share name confirms publishing. An empty list or error means the share is not being advertised.

## Rollback note

If you recreated the share and access still fails, remove the new share with `net share ShareName /delete` and restore the original share settings from your notes before continuing diagnosis. For a guided review,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult).
