# Windows System Restore & Recovery

[← Back to IT Systems Administration Labs](../README.md)

**Windows | System Protection | System Restore | Local Users and Groups | Command Prompt**

## Project Overview

This hands-on lab investigates how Windows System Restore affects system configuration and personal data. A controlled restore point was created, changes were introduced, and the system was restored and validated. An unexpected application startup error provided an additional fault-isolation exercise.

### Learning objectives

- Enable System Protection and create a manual restore point.
- Compare personal file retention with rollback of local accounts and optional Windows features.
- Validate recovery and identify the Undo System Restore option.
- Use command-line troubleshooting to distinguish file readability from application startup failure.

## Environment and tools

Windows training VM; System Properties, Local Users and Groups (`lusrmgr.msc`), Windows Features, and Command Prompt. The assignment permits either Windows 10 or Windows 11.

### Evidence and scope

Ten screenshots are embedded alongside the relevant procedures below. The original assignment is not republished. A separate pre-restoration Windows Features screenshot is unavailable; no missing evidence is fabricated.

### System Restore workflow

```mermaid
flowchart TD
 A["Create restore point"] --> B["Create file, user and group; enable Telnet Client"]
 B --> C["Perform System Restore"]
 C --> D["Preserved: personal text file"]
 C --> E["Reverted: local user, group and Telnet Client"]
 D --> F["Verify contents using CMD"]
```

This diagram summarizes the observed experiment, not a guarantee of identical results in every recovery.

## Part 1 — Enable System Protection and create a restore point

1. Open Start and search for **Create a restore point**.
2. In System Properties, select the C: drive under System Protection and click **Configure**.
3. Select **Turn on system protection** and apply the configuration.
4. Return to System Properties, click **Create**, enter a descriptive name, and confirm.
5. Wait for Windows to report successful creation.

![Successful restore point creation](screenshots/01-restore-point.webp)

**Result:** Windows confirmed creation of the recovery baseline. The restore point used later was dated December 3, 2026, 5:23:55 PM (VM local time).

**Why this matters:** System Protection retains point-in-time recovery information using allocated disk space. Older restore points may be removed when space is needed.

## Part 2 — Introduce controlled changes

### Step 1 — Create a personal text file

On the desktop, create a new text document, enter test content, and save it. This provides a personal-data test case created after the recovery baseline. The actual filename was `SystemRestoreTest.txt.txt`, as confirmed later through Command Prompt. A separate screenshot of initial file creation is unavailable.

### Step 2 — Create a local user and group

Open Run (Windows + R) and enter:

```text
lusrmgr.msc
```

In Local Users and Groups, create `RestoreTestUser` under Users and `RestoreTestGroup` under Groups. Add the test user to the custom group and inspect the user's **Member Of** tab.

![Local user properties and membership](screenshots/02-user-membership.webp)

Inspect the custom group's properties to verify the relationship from the group side.

![Custom group properties](screenshots/03-group-membership.webp)

**Result:** The user was a member of both Users and RestoreTestGroup. Local account and group information is system security configuration maintained by the Security Accounts Manager (SAM), rather than personal document data.

### Step 3 — Enable Telnet Client

1. Search Start for **Turn Windows features on or off**.
2. Locate **Telnet Client**.
3. Select its checkbox, click OK, and allow Windows to apply the change.

This feature was enabled for the restoration experiment only. No remote Telnet connection was required. A separate pre-restoration Windows Features screenshot is unavailable.

| Protocol | Default TCP port | Security |
|---|---|---|
| Telnet | 23 | Plaintext |
| SSH | 22 | Encrypted |

SSH is generally preferred for secure remote administration.

## Part 3 — Record predictions before recovery

| Change | Initial prediction |
|---|---|
| Desktop text file | Remains |
| RestoreTestUser | Remains |
| RestoreTestGroup | Remains |
| Telnet Client | Reverted |

The purpose of this experiment was to test the distinction between personal data and operating-system configuration rather than assume all changes would be handled identically.

## Part 4 — Perform System Restore

1. Reopen System Properties through **Create a restore point**.
2. Select **System Restore** and proceed through the wizard.
3. Choose the original restore point, verify its timestamp, and confirm with Finish.
4. Allow Windows to complete restoration and restart without interruption.
5. Sign in and inspect the completion message.

![Successful System Restore](screenshots/04-restore-success.webp)

**Result:** Windows reported that System Restore completed successfully and that personal documents were not affected.

## Part 5 — Validate the restored system

### Step 1 — Inspect the desktop file

The text file remained on the desktop. However, double-clicking it produced an application startup error.

![Application startup error when opening the retained file](screenshots/05-application-error.webp)

File presence was confirmed at this stage, but content readability still needed independent verification (see Part 6).

### Step 2 — Verify local user rollback

Open `lusrmgr.msc`, select Users, and inspect the account list.

![Local Users after restoration](screenshots/06-users-after.webp)

**Result:** RestoreTestUser was no longer listed.

### Step 3 — Verify local group rollback

Select Groups and inspect the group list.

![Local Groups after restoration](screenshots/07-groups-after.png)

**Result:** RestoreTestGroup was no longer listed.

### Step 4 — Verify Windows feature rollback

Reopen **Turn Windows features on or off** and locate Telnet Client.

![Telnet Client unchecked after restoration](screenshots/08-telnet-after.webp)

**Result:** The checkbox was unchecked, consistent with rollback of the feature installation.

## Part 6 — Troubleshooting: isolate the application startup error

Rather than reinstalling software or undoing System Restore, I used Command Prompt to test whether the file could be read independently of its associated application.

```cmd
cd %USERPROFILE%\Desktop
dir SystemRestoreTest*
type SystemRestoreTest.txt.txt
```

| Command | Purpose |
|---|---|
| cd | Navigate to the desktop |
| dir | Verify the filename and existence |
| type | Display the text contents without launching Notepad |

![Command Prompt verification of retained text file](screenshots/10-command-prompt.webp)

**Observed result:** The directory listing identified the file, and the type command displayed the original text. The double extension was present in the actual filename; hidden extensions are a possible explanation, not a verified cause.

**Conclusion:** File existence and readability were confirmed. The application-opening process failed, but the exact cause (application registration, file association, or another issue) was not established. No application repair was performed or claimed.

### Troubleshooting decision tree

```mermaid
flowchart TD
 A["Text file fails to open"] --> B{"File exists?"}
 B -->|Yes, verified| C["Read using CMD type"]
 B -.->|No| D["Investigate location, deletion and backups"]
 C --> E{"Contents readable?"}
 E -->|Yes, verified| F["File readable; application opening failed"]
 E -.->|No| G["Investigate permissions, storage and integrity"]
 F -.-> H["Investigate application startup and file association"]
```

Solid paths represent observed findings; dashed paths represent alternative outcomes or proposed next steps, not additional tests. The successful read does not prove the exact cause of the application error.

## Part 7 — Verify Undo System Restore

Reopen System Properties and select **System Restore** again. Inspect the wizard for the Undo System Restore option.

![Undo System Restore option](screenshots/09-undo-restore.png)

**Result:** The undo option was available. The undo operation was not executed.

## Experiment results — Predictions versus observations

| Change | Initial prediction | Verified outcome |
|---|---|---|
| Desktop text file | Remains | Remained; contents verified via CMD |
| RestoreTestUser | Remains | Reverted; account absent |
| RestoreTestGroup | Remains | Reverted; group absent |
| Telnet Client | Reverted | Reverted; checkbox unchecked |

Two of the four initial predictions matched the observed outcomes. The experiment illustrates that local accounts and groups are operating-system security configuration, not personal document data.

| System Restore | File backup |
|---|---|
| Recovers monitored system state | Recovers backed-up personal data |
| Can revert settings, drivers, applications and Registry changes | Can recover deleted or damaged backed-up files |
| Generally preserves personal documents | Not necessarily a full system recovery solution |

System Restore is not a substitute for file backups.

## Technical background — How System Restore works

| Technology | Role |
|---|---|
| System Protection | Controls restore point creation and storage allocation. |
| Volume Shadow Copy Service (VSS) | Coordinates point-in-time volume snapshots; System Restore uses snapshot infrastructure to support recovery of monitored system state. |
| Windows Registry | Stores system and application configuration that may be reverted. |
| Security Accounts Manager (SAM) | Maintains local account and group information; the observed rollback is consistent with recovery of system security state. |
| Windows Recovery Environment (WinRE) | Provides recovery tools, including System Restore when available, even if normal startup fails. |

These are explanatory concepts. VSS internals and Registry hives were not independently inspected, and WinRE was not used in this lab.

## Choosing the appropriate recovery method

| Recovery method | Typical use | Limitation |
|---|---|---|
| System Restore | Recent system change causes instability | Requires suitable restore point; can undo later system changes |
| Startup Repair | Windows fails to start | Targets startup problems |
| Driver Rollback | Recent driver update causes problems | Previous driver must be available |
| File backup | Personal files deleted or damaged | Requires usable backup |
| System Image Recovery | Recover from an existing system image | Can overwrite newer data on restored volumes |
| Reset This PC | Reinstall Windows when other options are unsuitable | Even Keep my files removes apps and resets settings; back up first |

These are additional administrative concepts, not procedures performed in the experiment. Select the least disruptive suitable method and verify recovery prerequisites.

## Applied IT support scenario — Hypothetical incident

**Reported issue:** A workstation becomes unstable after a software installation. The user is concerned about losing important documents.

**Recommended workflow:**

1. Gather symptoms, recent change history, business impact and relevant errors.
2. Verify backups, recovery credentials or BitLocker recovery key if applicable, and an appropriate restore point.
3. Evaluate targeted fixes before choosing System Restore; obtain authorization and arrange downtime.
4. Perform approved recovery and record the restore point and outcome.
5. Validate startup, affected applications, drivers, accounts, group membership, security settings, connectivity and representative personal files.
6. Reapply required security updates or approved configuration changes if reverted; document remaining issues and escalate as needed.

**Closure criteria:** The issue is resolved or escalated with evidence, required functionality and security controls are validated, and the user is informed. This scenario is illustrative; no actual workplace incident or additional recovery test was performed.

## Screenshot inventory

All ten uploaded screenshots are embedded in the corresponding sections above and stored in [screenshots/](screenshots/).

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

<details><summary>8. Can System Restore be used when Windows cannot boot normally?</summary>

Yes, through WinRE if an appropriate restore point exists. Recovery credentials or a BitLocker recovery key may be required.

</details>

<details><summary>9. What happens when allocated restore point storage fills?</summary>

Older restore points may be removed to make space.

</details>

<details><summary>10. Why did the local user and group disappear while the file remained?</summary>

Local accounts and groups are system security configuration; personal documents are generally excluded from System Restore rollback.

</details>

<details><summary>11. Does a restore point replace a file backup or system image?</summary>

No. These protect different kinds of state and have different recovery capabilities.

</details>

<details><summary>12. What did reading the file through CMD establish?</summary>

The file existed and its text was readable independently of the associated application. The exact cause of the application error remained unknown.

</details>

<details><summary>13. Could System Restore revert a recent security configuration?</summary>

Yes. Validate accounts, permissions, security settings and updates after recovery.

</details>

<details><summary>14. What should an administrator validate after restoration?</summary>

Startup, affected applications, drivers, accounts, group memberships, security controls, connectivity and representative personal data.

</details>

<details><summary>15. A new driver causes instability but Windows still starts. What recovery method should be considered first?</summary>

A targeted driver rollback may be less disruptive if available; System Restore is another option.

</details>

## References

- [Microsoft Support — System Restore](https://support.microsoft.com/windows/system-restore)
- [Microsoft Learn — type command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/type)
- [Microsoft Learn — Volume Shadow Copy Service](https://learn.microsoft.com/en-us/windows-server/storage/file-server/volume-shadow-copy-service)
- [Microsoft Learn — telnet](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/telnet)

[← Back to IT Systems Administration Labs](../README.md)
