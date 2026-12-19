---
title: "Windows Share Keeps Asking for Credentials: Stop the Rejected Password Loop"
description: "Diagnose a Windows share that keeps prompting for credentials, isolate stored-credential conflicts, and verify the fix with a direct SMB test."
seo_title: "Windows Share Keeps Asking for Credentials: Break the Prompt Loop"
seo_description: "Diagnose a Windows share that keeps prompting for credentials, isolate stored-credential conflicts, and verify the fix with a direct SMB test."
keywords:
  - "windows share keeps asking for credentials"
date: "2026-11-14T19:58:38+08:00"
publishDate: "2026-11-14T19:58:38+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

When a Windows share keeps asking for credentials, the prompt usually reappears because Windows is replaying a stored credential that the server rejects, not because you typed the password wrong. The dialog closes, the cached entry fails, and the same cached entry is offered again on the next attempt. Until that stored entry is removed or corrected, the loop repeats no matter how many times you retype the password.

This guide walks through the **windows share keeps asking for credentials** loop in a fixed order: confirm the symptom, isolate whether the problem is stored credentials or server-side rejection, repair the stored entry, then verify with a clean connection. Keep a note of each command you run so you can reverse it.

## Quick triage: which loop are you in?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Prompt reappears immediately after entering the correct password | Stale or conflicting entry in Windows Credential Manager | `cmdkey /list` and look for the server name or IP |
| Prompt appears, then "The user name or password is incorrect" | Account name format (domain vs. local) or password changed on the server | Try `\\server\share` with `DOMAIN\user` and `server\user` |
| Prompt appears only for one PC, other PCs connect fine | Cached credential or saved mapped drive on that PC | Check `net use` and Credential Manager on the failing PC |
| Prompt appears after a reboot or VPN reconnect | Mapped drive reconnecting with old credentials | Check `net use` for disconnected drives and stored entries |
| Prompt appears for an IP address but not the hostname | Credential stored under one name, connection made under the other | Compare entries for both `\\server` and `\\192.168.x.x` |

## Reproduce the failure before changing anything

Reproduce the loop once, deliberately, so you know exactly which name and account Windows is using. Open File Explorer, press `Ctrl+L`, and type the UNC path directly:

```
\\fileserver\projects
```

Enter the account. If the prompt returns, open an elevated Command Prompt and list what Windows has stored:

```
cmdkey /list
net use
```

`cmdkey /list` shows entries such as `Target: Domain:target=fileserver` or `Target: LegacyGeneric:target=fileserver`. `net use` shows mapped drives and their status, including `Unavailable` or `Disconnected` entries that will retry with old credentials.

If the share is reachable but the account is rejected, test SMB directly rather than through Explorer. This separates a credential problem from a share or permission problem:

```
net use \\fileserver\projects /user:DOMAIN\alice *
```

The `*` prompts for the password without storing it. If this succeeds, the account and share are fine and the loop is a stored-credential problem. If it fails with "System error 5" or "The user name or password is incorrect," the problem is on the account or server side. For a deeper isolation of that case, see [Windows Share Rejects Correct Credentials: Test SMB Directly to Isolate the Cause](/guides/windows-network-share-help-windows-share-not-showing-or-asking-fo-1794652418-2/).

Check the server side before blaming the client. On the file server, confirm the account is not locked, the password has not expired, and the share permissions and NTFS permissions both grant access. In Event Viewer on the server, look under **Windows Logs > Security** for failed logon events (4625) around the time of the prompt. The failure reason in the event often names the cause directly: bad password, account disabled, or logon type not granted.

## Repair the stored credential safely

Back up first. Export the current credential list so you can restore it if needed:

```
cmdkey /list > %USERPROFILE%\Desktop\cred-backup.txt
net use > %USERPROFILE%\Desktop\netuse-backup.txt
```

Then remove the conflicting entries. Delete both the hostname and IP variants if both exist:

```
cmdkey /delete:fileserver
cmdkey /delete:192.168.1.20
net use \\fileserver\projects /delete
```

If a mapped drive is stuck, remove it with `net use Z: /delete /y`. Then reconnect once with the correct account format and let Windows store the credential cleanly:

```
net use \\fileserver\projects /user:DOMAIN\alice /persistent:yes
```

If the account is local to the server rather than a domain account, use `fileserver\alice` instead. Mixing the two formats is a common cause of the loop, because Windows stores the credential under one name and the server expects the other.

For a mapped drive that keeps dropping or re-prompting after reboot, the stored credential and the persistent mapping can conflict. See [Mapped Drive Disappears After Reboot: Restore the Persistent Connection](/guides/windows-network-share-help-network-drive-disconnected-after-reboo-1794652433-5/) for the mapping-specific steps.

If the prompt rejects a correct account even after clearing stored credentials, the issue may be in the credential isolation layer rather than the share itself. [Network Credentials Prompt Rejects the Correct Account: Isolate the Stored Credential](/guides/windows-network-share-help-network-credentials-prompt-1794652422-3/) covers that case in more detail.

## Verification pass condition

After the repair, verify with a clean connection that does not reuse a cached entry. Close all Explorer windows, then run:

```
net use \\fileserver\projects /delete
net use \\fileserver\projects /user:DOMAIN\alice *
```

Enter the password once. The command should return "The command completed successfully" without a second prompt. Then open the UNC path in Explorer and confirm the folder contents load without a credential dialog. If the prompt returns only after a reboot, the stored credential is being recreated by a persistent mapping; check `net use` for entries marked `Unavailable` and remove them.

## Rollback if the repair makes things worse

If removing credentials breaks another connection, restore from the backup files you created. Re-add the entries with `cmdkey /add:fileserver /user:DOMAIN\alice /pass`, or restore the mapped drive with the original `net use` command from `netuse-backup.txt`. If you are unsure which entry was original, compare the backup file against `cmdkey /list` and re-add only the entries that were present before your changes.

For environments with multiple servers, VPNs, or domain trusts, the credential conflict can be spread across several layers. The [diagnostic kit](/diagnostic-kit/) provides a structured way to capture the relevant state before making changes. If you need help interpreting the results, you can [request a consultation](/#consult).

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## FAQ

### Why does Windows keep asking for the password even when it is correct?

Windows is replaying a stored credential that the server rejects. The prompt is not a fresh login attempt; it is the cached entry failing again. Remove the entry with `cmdkey /delete` and reconnect once with the correct account format.

### Should I use the hostname or the IP address when connecting?

Use whichever name the credential is stored under, and be consistent. If you connect by IP but the credential is stored under the hostname, Windows will prompt again. Delete both variants and reconnect using one name only.

### Does clearing Credential Manager affect other network connections?

It can. Credential Manager stores credentials for other servers, VPNs, and applications. Back up the list with `cmdkey /list` before deleting anything, and remove only the entries for the server causing the loop.

### Why does the prompt return only after a reboot?

A persistent mapped drive is reconnecting with an old or conflicting credential. Check `net use` for entries marked `Unavailable` or `Disconnected`, remove them, and reconnect with `/persistent:yes` using the correct account format.
