---
title: "Network Credentials Prompt Rejects Correct Account: Isolate Credential"
description: "Trace a rejected network credentials prompt to the stale credential Windows is actually sending, with cmdkey and net use checks plus a safe rollback."
seo_title: "Credential Prompt Rejects Correct Password: Isolate Stored Entry"
seo_description: "Trace a rejected network credentials prompt to the stale credential Windows is actually sending, with cmdkey and net use checks plus a safe rollback."
keywords:
  - "network credentials prompt"
date: "2026-11-14T19:58:38+08:00"
publishDate: "2026-11-14T19:58:38+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

A **network credentials prompt** that keeps rejecting a password you know is correct usually means Windows is not sending the account you typed. It is replaying a stored credential from Credential Manager, a cached SMB session, or a saved drive mapping, and the server evaluates that older entry instead. The prompt looks like an authentication failure, but the fault is often a stale identity on the client.

## Quick triage: what the prompt is really telling you

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Prompt reappears immediately after a correct password | Stale generic or domain credential in Credential Manager | `cmdkey /list` for the server name or IP |
| Prompt appears once, then access works until reboot | Cached session only; no persistent credential | `net use` and Task Scheduler logon scripts |
| Error 0x80070035 or "The specified network password is not correct" | Wrong identity sent, or account name format mismatch | Try `DOMAIN\user` and `SERVER\user` forms |
| Prompt appears only for one user profile | Credential stored under that profile, not the machine | Compare `cmdkey /list` under both accounts |
| Access denied after the prompt accepts the password | Share or NTFS permission problem, not credentials | Check share permissions and NTFS ACLs on the host |
| Prompt appears for an IP address but not the hostname | Credential stored against one target form only | Test both `\\hostname\share` and `\\IP\share` |

## Reproduce the failure before changing anything

Isolate which target form triggers the prompt. Open Command Prompt and test each path in turn, watching whether the prompt appears and what error follows.

```cmd
net use \\fileserver\shared
net use \\192.168.1.20\shared
net use \\fileserver.domain.local\shared
```

If one form prompts and another does not, the stored credential is bound to a specific target string. Windows keys credentials by the exact server name or address you typed, so `fileserver` and `192.168.1.20` are separate entries.

Next, list what Windows already holds:

```cmd
cmdkey /list
```

Look for entries whose target contains the server name, the IP address, or `Domain:target=`. A generic entry such as `Domain:target=fileserver` will be offered before any prompt, and if its password is outdated the prompt returns after the rejection.

Check active sessions and mappings:

```cmd
net use
net session
```

An existing session to the same server under a different account blocks a second identity. Windows will not open two SMB sessions to one server with different credentials from the same logon session, and the prompt can loop as a result.

For a deeper view, enable SMB client logging and check the event log after one failed attempt:

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-SmbClient/Security' -MaxEvents 20 |
  Format-Table TimeCreated, Id, Message -AutoSize
```

On the server side, the corresponding record is under `Microsoft-Windows-SMBServer/Security` and `Microsoft-Windows-SMBServer/Operational`. The client event usually names the account that was actually presented, which is the fastest way to confirm a stale identity.

## Isolate the stored credential

Work through these in order and stop when the prompt behaves correctly.

1. **Remove the exact stored entry.** Use the target string from `cmdkey /list`, not a guess:

```cmd
cmdkey /delete:fileserver
cmdkey /delete:192.168.1.20
```

2. **Drop the cached session.** Close Explorer windows pointing at the share, then:

```cmd
net use * /delete /y
```

This removes all mapped drives and sessions for the current user. Note them first with `net use` so you can restore them.

3. **Restart the Workstation service** to clear the SMB client cache:

```cmd
net stop workstation /y
net start workstation
```

4. **Reconnect with an explicit identity** rather than letting the prompt guess:

```cmd
net use \\fileserver\shared /user:DOMAIN\alice *
```

The asterisk prompts for the password without echoing it. If this succeeds, the account and password are fine and the problem was the stored entry.

5. **Check the account name format.** A local account on the server needs `SERVERNAME\user`. A domain account needs `DOMAIN\user` or `user@domain.local`. A bare username can resolve to the wrong identity and produce a rejection that looks like a bad password.

If the direct `net use` test also fails with the correct password, the problem is not the stored credential. Move to [Windows Share Rejects Correct Credentials: Test SMB Directly to Isolate the Cause](/guides/windows-network-share-help-windows-share-not-showing-or-asking-fo-1794652418-2/) and to [SMB Share Access Denied: When the Correct Account Is Rejected](/guides/windows-network-share-help-smb-share-access-denied-1794646006-2/) for permission-side checks.

## Repair, verification, and rollback

### Safe repair sequence

- Delete only the credential entries that match the failing target. Do not clear the whole vault; other applications depend on it.
- Recreate the connection with an explicit `/user:` value so the identity is unambiguous.
- If the share must persist across reboots, create the mapping with `/persistent:yes` and confirm the credential is stored under the same target string. See [Mapped Drive Disappears After Reboot: Restore the Persistent Connection](/guides/windows-network-share-help-network-drive-disconnected-after-reboo-1794652433-5/) if the mapping drops after restart.
- If a logon script or Group Policy Preference maps the drive, check that it does not specify a different account than the one you are testing. Conflicting scripts are a common source of a repeating prompt.

### Verification pass condition

Run the connection twice in a row from a fresh Command Prompt:

```cmd
net use \\fileserver\shared /delete /y
net use \\fileserver\shared /user:DOMAIN\alice *
net use \\fileserver\shared
```

The second `net use` should list the connection with status `OK` and no prompt. Open the share in Explorer, create and delete a small test file, then close and reopen Explorer. If no prompt appears on the second open, the stored credential is now correct. A prompt that returns on the second open means another entry or a policy is still supplying a different identity.

### Backup and rollback

Before deleting anything, export the current state:

```cmd
cmdkey /list > %USERPROFILE%\Desktop\cmdkey-before.txt
net use > %USERPROFILE%\Desktop\netuse-before.txt
```

To roll back, recreate the entries listed in those files with `cmdkey /add:<target> /user:<name> /pass` and re-map drives with `net use <drive>: <path> /persistent:yes`. If you changed a Group Policy Preference, restore the previous item in Group Policy Management Console and run `gpupdate /force`.

## When the prompt persists across profiles or machines

If the same prompt appears for every user on the machine, the cause is usually a machine-level setting rather than a per-user credential: an SMB signing or encryption mismatch, a disabled guest fallback, or a name resolution problem that sends the request to a different host. Confirm the resolved address first:

```cmd
ping fileserver
nslookup fileserver
```

A hostname that resolves to two addresses, one of which is a different server, will produce intermittent rejections that look like credential failures. For multi-subnet or multi-server environments where the prompt appears only from certain locations, the [diagnostic kit](/diagnostic-kit/) collects the credential, session, and event data needed to compare them side by side.

If the share is reachable but never appears in the network list, the issue is discovery rather than credentials; see [Shared Folder Invisible to Another PC: Diagnose the Missing Share](/guides/windows-network-share-help-windows-shared-folder-not-accessible-1794652429-4/).

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## FAQ

### Why does Windows keep prompting even after I enter the correct password?

Because the prompt is not evaluating the password you just typed in isolation. Windows first offers any stored credential matching the target, and if that entry is stale the server rejects it and the prompt returns. Delete the matching entry with `cmdkey /delete:<target>`, clear sessions with `net use * /delete /y`, then reconnect with an explicit `/user:` value.

### Should I use the server name or the IP address in the credential?

Use whichever form you actually type when connecting, and be consistent. Windows stores credentials per target string, so a credential saved for `fileserver` is not used when you connect to `192.168.1.20`. Pick one form, delete entries for the other, and map the share using the same string every time.

### Does clearing Credential Manager remove my saved passwords for other apps?

Only if you delete those entries. `cmdkey /delete:<target>` removes one entry. Avoid using the "delete all" options in the Credential Manager control panel unless you have exported the list first with `cmdkey /list`.

### The prompt accepts the password but access is still denied. What now?

That is a permissions problem, not a credential problem. Check share permissions and NTFS ACLs on the host for the account that was actually presented, which the SMB client event log will name. If the account is correct and permissions look right, test from a second machine to rule out a client-side policy.

If you have worked through the isolation steps and the prompt still returns, the remaining variables are usually policy and network path. A short review of the environment with the [consultation option](/#consult) is a reasonable next step before changing server-side settings.
