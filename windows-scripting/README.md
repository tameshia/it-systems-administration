# Windows Batch and PowerShell Scripting

[← Back to IT Systems Administration Labs](../README.md)

**Windows 10 | Windows 11 | Batch | PowerShell | SMB | Network Drive Mapping**

## Project overview

Created and tested two scripts that map the same remote file share to Z:. Diagnosed an existing drive-letter conflict and resolved an active directory-search warning without forcing disconnection.

## Environment

- Windows 10 VM: ws1w10; Windows hostname DESKTOP-DMDF4ET.
- Windows 11 VM: ws1w11; client running the scripts.
- Shared folder: ScriptShare.
- Tools: Notepad, Command Prompt, Windows PowerShell, File Explorer.

## Part 1 — Create the share

Create ScriptShare on Windows 10 and enable sharing in folder Properties. The Sharing tab displayed the actual UNC path. The VM display name differs from its Windows hostname.

![Shared folder properties](screenshots/01-share.png)

## Part 2 — Batch scripting

Save the following as [MapNetworkDrive.bat](scripts/MapNetworkDrive.bat) using Notepad's All files option.

```bat
net use Z: \\DESKTOP-DMDF4ET\ScriptShare
pause
```

| Command | Purpose |
|---|---|
| net use | Connect to or manage network resources |
| Z: | Assign the local drive letter |
| UNC path | Identify the remote host and share |
| pause | Keep the console open for review |

![Batch script](screenshots/02-batch-script.webp)

Double-click the file. Command Prompt reported successful completion.

![Batch execution](screenshots/03-batch-success.webp)

Open This PC and access Z: to independently validate the mapping.

![Batch mapping verified](screenshots/04-batch-verification.webp)

## Part 3 — PowerShell scripting

Disconnect the previous mapping before running the next script. Save [MapNetworkDrive.ps1](scripts/MapNetworkDrive.ps1) using Notepad.

```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root "\\DESKTOP-DMDF4ET\ScriptShare" -Persist
pause
```

![PowerShell script](screenshots/05-powershell-script.webp)

| Parameter | Purpose |
|---|---|
| -Name Z | Drive name |
| -PSProvider FileSystem | File-system provider |
| -Root | Remote UNC path |
| -Persist | Create a Windows network mapping accessible outside PowerShell |

Right-click the script and choose Run with PowerShell. An execution policy confirmation appeared and was approved for this locally authored lab script. The exact policy and scope were not independently inspected.

![Execution policy prompt](screenshots/06-execution-policy.webp)

## Part 4 — Troubleshooting and resolution

The initial PowerShell attempt failed with “The local device name is already in use.”

![Drive-letter conflict](screenshots/07-drive-conflict.png)

Run the following to inspect network mappings:

```cmd
net use
```

The output confirmed that Z: still pointed to ScriptShare.

![Existing mapping](screenshots/08-existing-mapping.webp)

Attempt to remove the specific mapping:

```cmd
net use Z: /delete
```

Windows warned of open files or incomplete directory searches.

![Disconnection warning](screenshots/09-disconnection-warning.webp)

Rather than force disconnection, I closed File Explorer displaying Z: and retried the command. The mapping was deleted successfully without a forced closure. This supports the theory that the open Explorer window was maintaining activity on the connection.

![Successful removal](screenshots/10-removal-success.webp)

Run net use again to verify removal.

![No remaining mappings](screenshots/11-removal-verified.webp)

## Part 5 — Retest and validate

Run the unchanged PowerShell script again. It returned Z, FileSystem, the correct root, 27.39 GB used and 21.99 GB free.

![Successful PowerShell execution](screenshots/12-powershell-success.png)

Open Z: in File Explorer to verify access outside PowerShell.

![PowerShell mapping verified](screenshots/13-powershell-verification.webp)

## Batch versus PowerShell

| Batch | PowerShell |
|---|---|
| Traditional command interpreter | Object-oriented automation shell |
| net use | New-PSDrive |
| Text output | Structured objects displayed as a table |
| .bat | .ps1 |

## Administrative and security takeaways

- Verify results independently rather than relying solely on success messages.
- Disconnect an existing mapping before reusing its letter.
- Save work and close open files before disconnecting network resources.
- Network discovery is distinct from direct access to a known UNC path.
- Mapping a drive does not grant additional share or NTFS permissions.
- Review scripts before execution; execution policy is not a security boundary.
- Avoid hardcoding credentials. Use authorized user contexts.
- ASCII-only batch files can use ANSI or UTF-8 without BOM; Windows PowerShell 5.1 may require UTF-8 with BOM for non-ASCII script text.
- Scope Global can be useful for persistent mappings created in scripts, but it was not part of the verified script here.

## Review questions

<details><summary>1. Why map a network share?</summary>

To provide convenient drive-letter access without copying remote files.

</details>
<details><summary>2. Why use pause?</summary>

To keep the console open so execution results can be reviewed.

</details>
<details><summary>3. How can a valid script fail on its first line?</summary>

An incompatible character encoding or BOM can interfere with command interpretation.

</details>
<details><summary>4. How do you independently verify a mapping?</summary>

Open the mapped drive in File Explorer.

</details>
<details><summary>5. Why disconnect before reusing Z:?</summary>

To avoid a drive-letter conflict and independently validate the second script.

</details>
<details><summary>6. Why can direct access work with discovery disabled?</summary>

A known UNC path does not require browsing the network for devices.

</details>
<details><summary>7. What does Persist do?</summary>

Creates a Windows mapped network drive rather than only a PowerShell drive.

</details>
<details><summary>8. What does execution policy do?</summary>

Helps prevent unintended script execution; it is not a complete security boundary.

</details>
<details><summary>9. What should you do before running an unfamiliar script?</summary>

Verify its source and review its contents.

</details>
<details><summary>10. What should you do before forcing disconnection?</summary>

Check for unsaved work and close files and applications using the drive.

</details>

## References

- [Microsoft Learn: New-PSDrive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-psdrive)
- [Microsoft Learn: About execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
- [Microsoft Learn: About character encoding](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_character_encoding)
- [Microsoft Learn: net use](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/gg651155(v=ws.11))
- [Microsoft Learn: pause](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pause)

## Evidence status

Thirteen screenshots are prepared for manual upload into screenshots/. Image links will resolve after upload. The Network Discovery warning is intentionally excluded. No additional scripting exercises are claimed.

[← Back to IT Systems Administration Labs](../README.md)
