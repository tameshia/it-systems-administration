# Windows System Restore & Recovery

[← Back to IT Systems Administration Labs](../README.md)

**Windows | System Protection | System Restore | Local Users and Groups | Command Prompt**

## Overview

This hands-on lab investigates how Windows System Restore affects system configuration and personal data. A controlled restore point was created, changes were introduced, and the system was restored and validated. An unexpected application startup error provided an additional fault-isolation exercise.

## Objectives

- Enable System Protection and create a manual restore point.
- Compare personal file retention with rollback of local accounts and optional Windows features.
- Validate recovery and identify the Undo System Restore option.
- Use command-line troubleshooting to distinguish file readability from application startup failure.

## Environment and tools

Windows training VM; System Properties, Local Users and Groups (`lusrmgr.msc`), Windows Features, and Command Prompt. The assignment permits either Windows 10 or Windows 11.

## Establishing a recovery baseline

Opened **Create a restore point**, enabled System Protection for C:, and created a manual restore point. Windows confirmed successful creation. The restore point used in the experiment was dated December 3, 2026, 5:23:55 PM (VM local time).

## Controlled changes

1. Created a desktop text document after the restore point.
2. Created the local account `RestoreTestUser` and group `RestoreTestGroup`.
3. Verified the account's membership in both Users and RestoreTestGroup.
4. Enabled Telnet Client for the recovery experiment; no remote Telnet connection was required.

## Predictions and results

| Change | Initial prediction | Observed after restoration |
|---|---|---|
| Desktop text file | Remains | Remained; contents verified via CMD |
| RestoreTestUser | Remains | Reverted; account absent |
| RestoreTestGroup | Remains | Reverted; group absent |
| Telnet Client | Reverted | Reverted; checkbox unchecked |

## Performing and validating System Restore

Opened System Restore from System Properties, selected the earlier restore point, confirmed the operation, and allowed Windows to restart. Windows reported successful restoration. Local Users and Groups and Windows Features were inspected afterward to verify the rollback.

The results illustrate that local account and group information is operating-system security configuration, not personal document data. System Restore can revert system settings, Registry state, drivers, and applications while generally preserving personal files. It is not a substitute for file backups.

## Troubleshooting: application startup error

**Symptom:** The desktop text file remained visible, but attempting to open it produced an application startup error.

**Investigation:** Instead of reinstalling software or undoing the restoration, I tested whether the file could be read independently of its associated application.

Commands used:

```cmd
cd %USERPROFILE%\Desktop
dir SystemRestoreTest*
type SystemRestoreTest.txt.txt
```

**Observed result:** The directory listing identified the file, and the type command displayed the original text. The double extension was present in the actual filename; hidden extensions are a possible explanation, not a verified cause.

**Conclusion:** File existence and readability were confirmed. The application-opening process failed, but the exact cause (application registration, file association, or another issue) was not established. No application repair was performed or claimed.

## Undo System Restore

Reopened the System Restore wizard and verified that **Undo System Restore** was available. The undo operation was not executed.

## Screenshot gallery

All ten screenshot files are present in the repository. Click an image to view it at full size.

<table>
<tr>
<td width="50%"><a href="screenshots/01-restore-point.webp"><img src="screenshots/01-restore-point.webp" alt="Restore point confirmation" width="100%"></a><br><strong>Restore point confirmation</strong></td>
<td width="50%"><a href="screenshots/02-user-membership.webp"><img src="screenshots/02-user-membership.webp" alt="User membership" width="100%"></a><br><strong>User membership</strong></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><a href="screenshots/03-group-membership.webp"><img src="screenshots/03-group-membership.webp" alt="Group membership" width="100%"></a><br><strong>Group membership</strong></td>
<td width="50%"><a href="screenshots/04-restore-success.webp"><img src="screenshots/04-restore-success.webp" alt="Successful restoration" width="100%"></a><br><strong>Successful restoration</strong></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><a href="screenshots/05-application-error.webp"><img src="screenshots/05-application-error.webp" alt="Application startup error" width="100%"></a><br><strong>Application startup error</strong></td>
<td width="50%"><a href="screenshots/10-command-prompt.webp"><img src="screenshots/10-command-prompt.webp" alt="Command Prompt file verification" width="100%"></a><br><strong>Command Prompt file verification</strong></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><a href="screenshots/06-users-after.webp"><img src="screenshots/06-users-after.webp" alt="Local Users after restoration" width="100%"></a><br><strong>Local Users after restoration</strong></td>
<td width="50%"><a href="screenshots/07-groups-after.png"><img src="screenshots/07-groups-after.png" alt="Local Groups after restoration" width="100%"></a><br><strong>Local Groups after restoration</strong></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><a href="screenshots/08-telnet-after.webp"><img src="screenshots/08-telnet-after.webp" alt="Telnet Client after restoration" width="100%"></a><br><strong>Telnet Client after restoration</strong></td>
<td width="50%"><a href="screenshots/09-undo-restore.png"><img src="screenshots/09-undo-restore.png" alt="Undo System Restore" width="100%"></a><br><strong>Undo System Restore</strong></td>
</tr>
</table>

A separate pre-restoration Windows Features screenshot is not available in the conversation evidence. No screenshot is fabricated.

## Administrative and security takeaways

- Establish recovery options before significant system changes.
- Restore points use allocated disk space and older points may be removed.
- Local account information is maintained by the Security Accounts Manager (SAM).
- Standard Telnet uses plaintext communications (TCP 23); SSH (TCP 22) is generally preferred for secure remote administration.
- Validate recovery with independent tests rather than assuming that a successful restoration message proves every outcome.
- Preserve personal data with separate backups.

## Review questions

<details><summary>1. Why create a restore point before installing a driver?</summary>

It provides a recovery option if the driver introduces instability.

</details>
<details><summary>2. Why does System Protection require disk space?</summary>

To retain restore point information used to recover earlier system state.

</details>
<details><summary>3. Can System Restore recover a deleted personal document?</summary>

It is not designed for that purpose. Use a file backup if available.

</details>
<details><summary>4. Which component maintains local account information?</summary>

Security Accounts Manager (SAM).

</details>
<details><summary>5. Why prefer SSH over Telnet?</summary>

SSH encrypts communications; standard Telnet does not.

</details>
<details><summary>6. A text file will not open after restoration. What should you test first?</summary>

Use an independent reader such as the CMD type command to establish whether the file is readable before attempting application repair.

</details>
<details><summary>7. What is the difference between System Restore and Undo System Restore?</summary>

System Restore returns monitored system state to an earlier point; Undo System Restore reverses an eligible previous restoration.

</details>

## References

- [Microsoft Support — System Restore](https://support.microsoft.com/windows/system-restore)
- [Microsoft Learn — type command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/type)
- [Microsoft Learn — Volume Shadow Copy Service](https://learn.microsoft.com/en-us/windows-server/storage/file-server/volume-shadow-copy-service)
- [Microsoft Learn — telnet](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/telnet)

[← Back to IT Systems Administration Labs](../README.md)
