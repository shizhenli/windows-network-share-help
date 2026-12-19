---
title: "Network Drive Disconnected After Reboot: Restore the Persistent Mapping"
description: "Diagnose why a mapped drive drops after reboot, check stored credentials and logon scripts, then repair and verify the mapping without data loss."
seo_title: "Network Drive Disconnected After Reboot: Fix Persistent Mapping"
seo_description: "Diagnose why a mapped drive drops after reboot, check stored credentials and logon scripts, then repair and verify the mapping without data loss."
keywords:
  - "network drive disconnected after reboot"
date: "2026-11-15T19:17:45+08:00"
publishDate: "2026-11-15T19:17:45+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

A mapped drive that shows a red X or vanishes entirely after every restart is usually not a broken share. In most cases the mapping was created in a session that does not survive logoff, or Windows is reconnecting before the network and credentials are ready. **network drive disconnected after reboot** is the symptom; the cause is almost always persistence, credential storage, or timing.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Drive letter missing from File Explorer entirely | Mapping was created without persistence, or a logon script failed | `net use` in a new Command Prompt |
| Drive present but red X, opens after a click | Reconnect attempted before network was ready | Event Viewer System log at boot time |
| Prompts for credentials on every reboot | Credential not saved, or saved under a different account | `cmdkey /list` and Credential Manager |
| Works for one user, not another on the same PC | Mapping stored per-user profile, not per-machine | Compare `net use` output under each account |
| Drive reconnects on Wi-Fi but not Ethernet (or vice versa) | Network profile or adapter readiness timing | Check whether the adapter is up before logon completes |
| Drive disappears only after a Windows update | Logon script, GPO, or driver change | Review recent Group Policy and script changes |

## Confirm what Windows actually thinks the mapping is

Open an elevated or standard Command Prompt as the affected user and list current mappings:

```
net use
```

Look at the status column. `OK` means connected now. `Unavailable` or `Disconnected` means Windows knows about the mapping but cannot reach it. If the drive is absent from the list entirely, the mapping was never persisted for this profile.

Next, check stored credentials for that server:

```
cmdkey /list
```

You should see an entry such as `Target: Domain:target=\\fileserver` or `Target: LegacyGeneric:target=\\fileserver\share`. If nothing matches the server name, Windows has no saved credential and will prompt or fail at logon. If an entry exists but points to a different username than the one you expect, that stale entry is the problem.

For deeper detail, open Event Viewer and inspect:

- `Applications and Services Logs > Microsoft > Windows > SMBClient > Connectivity`
- `Windows Logs > System` around the boot timestamp
- `Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational` if the drive comes from a GPO

A common pattern is an SMBClient error at boot followed by a successful connection a few seconds later. That confirms a timing problem rather than a permissions problem.

## Reproduce the failure deliberately

Before changing anything, reproduce the fault so you can verify the fix later. Disconnect the mapping, then reconnect it the same way it was originally created:

```
net use Z: /delete
net use Z: \\fileserver\share /persistent:yes
```

Reboot and check `net use` again. If the drive returns, the original mapping was created with `/persistent:no` or through a temporary Explorer action. If it fails again, the problem is credential storage or network readiness.

To separate those two, test the share directly without a drive letter:

```
net use \\fileserver\share /user:DOMAIN\username
```

If this succeeds immediately after logon but the mapped drive does not, the share and credentials are fine and the issue is persistence or timing. If this also fails, work through the credential and access path first — see [Network Credentials Prompt Rejects the Correct Account: Isolate the Stored Credential](/guides/windows-network-share-help-network-credentials-prompt-1794652422-3/) and [SMB Share Access Denied: When the Correct Account Is Rejected](/guides/windows-network-share-help-smb-share-access-denied-1794646006-2/).

## Safe repair steps

Work through these in order and stop when the drive survives a reboot.

1. **Recreate the mapping with persistence.** Delete the old mapping and recreate it explicitly:

```
net use Z: /delete /y
net use Z: \\fileserver\share /persistent:yes
```

2. **Store the credential correctly.** If a prompt appears, tick the option to remember the credential. Then confirm with `cmdkey /list`. If the wrong account is stored, remove it:

```
cmdkey /delete:Domain:target=\\fileserver
```

Reconnect once and enter the correct account.

3. **Check the logon script or GPO.** If the drive is delivered by a script, confirm the script runs after the network is available. In Group Policy, review `User Configuration > Preferences > Windows Settings > Drive Maps`. A mapping set to `Update` with `Reconnect` enabled behaves differently from `Create`. If the share is invisible to other machines as well, start with [Shared Folder Invisible to Another PC: Diagnose the Missing Share](/guides/windows-network-share-help-windows-shared-folder-not-accessible-1794652429-4/).

4. **Address timing on slow-booting machines.** On laptops and machines with slow network initialization, a mapping can fail before the adapter is up. Enabling `Always wait for the network at computer startup and logon` in Group Policy (`Computer Configuration > Administrative Templates > System > Logon`) delays logon until the network is ready. This is a trade-off: logon takes longer.

5. **Check the network profile.** A share on a network Windows classifies as Public may be blocked. Confirm the profile in `Settings > Network & Internet > Status > Properties` and set it to Private on trusted networks.

## Verification pass condition

The fix is confirmed only when all of the following are true after a full restart, not a fast startup resume:

- `net use` shows the drive with status `OK` without any manual action.
- The drive opens in File Explorer and a file can be read and written.
- `cmdkey /list` shows exactly one credential entry for the server, under the correct account.
- No credential prompt appears during logon.

If any of these fail, the mapping is still not persistent and the repair is incomplete.

## Backup and rollback

Before changing mappings or credentials, record the current state so you can return to it:

```
net use > C:\temp\netuse-before.txt
cmdkey /list > C:\temp\cmdkey-before.txt
```

If a change makes things worse, restore the previous mapping with the same `net use` command and re-add the credential through Credential Manager. For GPO-driven mappings, export the policy before editing it and import the backup if the new setting causes logon delays or missing drives. Keep the exported files until the machine has survived at least two clean reboots.

## FAQ

### Why does my mapped drive disconnect after every reboot even though the password is correct?

Because the mapping was created without persistence, or the credential was never saved for that user profile. Check `net use` and `cmdkey /list` after logon. If the drive is absent from `net use`, recreate it with `/persistent:yes` and save the credential when prompted.

### Does Fast Startup affect mapped drives after reboot?

Yes. Fast Startup can resume a session state that predates the network connection, so the mapping may not reconnect. A full restart (Shift + Restart) or disabling Fast Startup in `Control Panel > Power Options > Choose what the power buttons do` gives a cleaner test.

### Why does the drive work for one user but not another on the same PC?

Mappings and stored credentials are per-user. A mapping created under one account does not exist for another. Log in as the affected user, run `net use` and `cmdkey /list`, and recreate the mapping in that profile.

### Can a Group Policy drive map override my manual mapping?

Yes. A GPO drive map with the same letter can replace or remove a manual mapping at logon. Check `User Configuration > Preferences > Windows Settings > Drive Maps` and the Group Policy Operational log before troubleshooting further.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the drive still drops after these steps, the environment likely involves multiple policies, scripts, or credential stores interacting. The [diagnostic kit](/diagnostic-kit/) is built for that kind of layered setup, and you can [request a consultation](/#consult) if you want a second set of eyes on the configuration.
