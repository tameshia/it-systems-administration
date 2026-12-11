# IT120 / A+ Core 2 — Lab-Based Study Reference

[Back to IT Systems Administration Labs](../README.md)

Independent study notes based on completed labs, not an official exam outline or actual exam questions. Use Ctrl+F (or Find on Page on mobile) to locate commands, errors, event IDs and terms. Commands that change configuration are examples for authorized lab systems only. Verify the target, privileges and backups before making changes.

## Quick navigation
- [Windows tools and commands](#1-windows-tools-and-commands)
- [Startup and recovery](#2-startup-and-recovery)
- [Registry](#3-registry)
- [Security and auditing](#4-security-and-auditing)
- [Disks and RAID](#5-disks-and-raid)
- [Device Manager and Task Scheduler](#6-device-manager-and-task-scheduler)
- [Ubuntu installation](#7-ubuntu-installation)
- [Linux commands and permissions](#8-linux-commands-and-permissions)
- [Sharing and backup](#9-sharing-and-backup)
- [Remote Desktop](#10-remote-desktop)
- [System Restore](#11-system-restore)
- [Scripting](#12-scripting)
- [Capstone troubleshooting](#13-capstone-troubleshooting)
- [Practice questions](#14-practice-questions)

## 1. Windows tools and commands

| Tool / Run command | Purpose |
|---|---|
| compmgmt.msc | Computer Management: users, disks, events and more |
| devmgmt.msc | Device Manager: hardware, drivers, device status |
| diskmgmt.msc | Disk Management: initialize, partition, format, volumes |
| taskschd.msc | Task Scheduler: automated tasks |
| lusrmgr.msc | Local Users and Groups (supported Windows editions) |
| secpol.msc | Local Security Policy |
| gpedit.msc | Local Group Policy Editor |
| eventvwr.msc | Event Viewer |
| services.msc | Windows services |
| regedit | Registry Editor |
| msconfig | System Configuration, boot options |
| msinfo32 | System Information |
| winver | Windows version |
| ncpa.cpl | Network adapters and protocol bindings |
| wf.msc | Windows Defender Firewall with Advanced Security |
| inetcpl.cpl | Internet Properties, LAN proxy settings |
| SystemPropertiesProtection.exe | System Protection and restore points |
| rstrui.exe | System Restore |
| mstsc | Remote Desktop Connection |
| optionalfeatures.exe | Turn Windows features on/off |
| cmd / powershell | Command Prompt / Windows PowerShell |

| CMD command | Function |
|---|---|
| dir / dir /a | List files / include hidden entries |
| cd .. / cd \ | Parent / root of current drive |
| cd /d D:\Folder | Change drive and directory together |
| mkdir Backup1 | Create directory |
| echo test > log.txt | Create/overwrite text |
| echo test >> log.txt | Append text |
| type log.txt | Read text in console |
| copy log.txt Backup1\ | Copy file |
| xcopy / robocopy | Directory copying / advanced robust copying |
| move / ren | Move / rename |
| del file.txt | Delete file |
| rmdir folder | Remove empty directory |
| rmdir /s folder | Remove directory tree; destructive |
| cls | Clear screen |
| command /? | Command-specific help |
| whoami / hostname | Current identity / machine name |
| ipconfig /all | Detailed IP, DHCP, gateway, DNS and MAC information |
| ipconfig /release / ipconfig /renew | Release / request DHCP configuration |
| ipconfig /flushdns | Clear DNS resolver cache |
| ping host | ICMP echo reachability |
| tracert host | Trace network hops |
| nslookup name | Query DNS |
| netstat -ano | Connections/listening ports, numeric addresses, PID |
| tasklist | List processes |
| sfc /scannow | Check and repair protected system files; elevated |
| DISM /Online /Cleanup-Image /RestoreHealth | Repair running Windows component store; elevated |
| chkdsk C: | Check file system; /f fixes errors, /r checks bad sectors and attempts readable-data recovery |
| shutdown /a | Abort pending timed shutdown/restart |
| net user | List local users |
| net localgroup | List local groups |
| net use | List mapped network connections |

Single > overwrites; >> appends. && executes next command only after success in CMD. Quote paths containing spaces. Use an elevated shell when required. SFC is not a personal file recovery tool. A started scan is not proof of completed repair.

[Command Prompt lab](../windows-command-prompt/README.md)

## 2. Startup and recovery

| Concept | Meaning |
|---|---|
| BIOS | Traditional firmware initializes hardware and begins boot |
| UEFI | Modern firmware, supports EFI boot files and Secure Boot |
| POST | Power-on self-test |
| Boot order | Priority of boot devices; changing priority is not disabling a device |
| PXE | Network boot |
| Secure Boot | Validates trusted boot components; not disk encryption |
| TPM / BitLocker | Hardware-backed security functions / volume encryption |
| BCD | Boot Configuration Data |
| bcdedit | Inspect/edit boot configuration; elevated |
| WinRE | Recovery environment: Startup Repair, System Restore, CMD, Startup Settings |
| Safe Mode | Minimal drivers/services for fault isolation; networking variant adds network support |
| Startup Repair | Attempts to fix startup-related faults |

Typical UEFI flow: firmware → Windows Boot Manager → Windows loader → kernel → sign-in.

Lab: an intentionally incorrect BCD systemroot (\fakedirectory) prevented normal startup. Restoring the correct Windows system directory resolved it. Inspect BCD and identify the proper loader and volume before editing; WinRE drive letters may differ. Do not copy a boot identifier blindly. Use bcdedit /enum to inspect. Recovery entry: Shift+Restart or Advanced Startup, then Troubleshoot > Advanced options. If Safe Mode succeeds, consider drivers, services or startup software. If system files are corrupt, consider DISM/SFC as appropriate. Reset/reinstall is a later option, not the first response.

[Startup lab](../windows-startup-recovery/README.md)

## 3. Registry

Registry = hierarchical configuration database. Key = folder-like container; value = named setting with a data type.

| Hive | Scope |
|---|---|
| HKLM | Machine-wide configuration |
| HKCU | Current user's configuration |
| HKU | Loaded user profiles |
| HKCR | Merged file association and COM registration view |
| HKCC | Current hardware profile |

REG_SZ = string; REG_DWORD = 32-bit integer; REG_QWORD = 64-bit integer; REG_BINARY = binary; REG_MULTI_SZ = multiple strings; REG_EXPAND_SZ = expandable string.

Lab key: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion; RegisteredOwner value; verify with winver. Export selected key before editing, modify, verify and restore original value. A .reg import merges settings; it may not remove newly created values absent from the backup. A key export is not a full system backup. SAM maintains local account security data.

[Registry lab](../windows-registry-editor/README.md)

## 4. Security and auditing

Authentication verifies identity; authorization determines what the identity can do. Least privilege grants only required access. Standard users normally cannot make system-wide administrative changes. UAC prompts for elevation; group membership is not identical to an elevated token.

Local Security Policy:
- Account Policies > Password Policy: length, history, age, complexity.
- Account Lockout Policy: threshold, duration and reset counter. Do not assume the threshold is always five.
- Local Policies > User Rights Assignment: Allow/Deny log on locally, Allow/Deny log on through Remote Desktop Services, Shut down the system. Deny logon rights override applicable allow rights.
- Local Policies > Security Options: Interactive logon message title/text; Shutdown: Allow system to be shut down without having to log on.
- Advanced Audit Policy Configuration > System Audit Policies > Logon/Logoff and Object Access.
- File auditing requires appropriate Audit File System policy AND matching auditing entry (SACL) on object.
- Password complexity normally requires three of five character categories and restrictions involving account/full name; it does not necessarily require a special character.

DACL = Decisions (allow/deny permissions); SACL = Surveillance (auditing). ACL = list of access control entries. SID = security identifier. Group policies may override local policy.

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff / session ended |
| 4647 | User initiated logoff |
| 4663 | Attempt to access an object; inspect actual accesses |
| 4740 | Account locked out |

Logon types: 2 interactive; 3 network; 5 service; 10 remote interactive (RDP). 4625 status 0xC000006D with substatus 0xC000006A indicates bad password. 127.0.0.1 is loopback. In 4663, WriteData/AppendData indicates write-related access; a background read is not evidence of modification. Compare account, object, process, access mask, time and Logon ID. 4647 and 4634 are not automatically the same session; correlate on the same computer using the Logon ID. Repeated failures warrant investigation, not automatic attribution to an attack.

[Local Security Policy lab](../windows-local-security-policy/README.md)

## 5. Disks and RAID

Apartment analogy: disk = building; GPT = layout plan; partition = apartment; volume = usable storage; NTFS = organization/access rules; drive letter = address.

| Term | Meaning |
|---|---|
| MBR | Legacy partition scheme; typically 2 TiB limit with 512-byte sectors, four primary entries (or extended partition) |
| GPT | Modern GUID partition table, supports larger disks and more partitions |
| NTFS | Windows filesystem with ACLs, journaling, compression and other features |
| FAT32 | Broad compatibility; individual file size limit just under 4 GiB |
| exFAT | Removable storage, large files, no NTFS-style ACLs |
| ext4 | Common Linux filesystem |
| Basic disk | Conventional partitions |
| Dynamic disk | Legacy Windows logical volume management; not preferred for new deployments |
| Unallocated (black bar) | Disk space not assigned to a partition/volume |
| Primary partition (dark blue bar) | Allocated partition on basic disk |
| Volume free space | Unused space inside formatted volume |

DiskPart sequence (destructive clean/format ONLY on a verified disposable disk):
```text
diskpart
list disk
select disk 4
detail disk
clean
convert gpt
create partition primary
list partition
format fs=ntfs quick
assign letter=E
detail partition
list volume
exit
```
Disk 4 and E were specific to the lab. clean removes partition information; clean all writes zeroes to addressable sectors and takes longer (not executed in lab; not a universal SSD sanitization method). Quick format creates filesystem structures without a full surface check. DiskPart free = unallocated space; volume free = remaining space for files. Lab: 0 B disk free but 85 MB volume free.

| Layout | Minimum disks | Capacity with equal disks | Fault tolerance |
|---|---:|---|---|
| Simple | 1 | One extent/disk in basic example | None |
| Spanned | 2 | Sum of extents | None |
| RAID 0 striped | 2 | N × smallest | None |
| RAID 1 mirrored | 2 | One member's capacity for two-way mirror | One member failure |
| RAID 5 | 3 | (N−1) × smallest | One disk failure |
| RAID 10 | 4 | N/2 × smallest | Depends on which mirrors fail |

RAID is not backup. A mirror duplicates data, including unwanted changes/deletions. Lab: two 97 MB extents formed 194 MB spanned volume. Capstone: two 100 MB disks had only 68 MB unallocated each after dynamic conversion; 60 MB mirror succeeded. Recheck actual capacity after conversion.

[DiskPart lab](../windows-diskpart-management/README.md) · [Windows Management lab](../windows-management-part-ii/README.md)

## 6. Device Manager and Task Scheduler

Device Manager: Disable prevents use without removing device listing; Uninstall removes device instance/driver association; Roll Back Driver restores prior driver when available; Update Driver searches/selects driver. Code 22 = disabled device. Code 28 = drivers not installed. Code 10 = device cannot start. Yellow warning indicates issue; inspect Properties > General > Device status.

Task Scheduler: trigger = when; action = what; conditions = requirements; settings = behavior; execution account = whose permissions. Ready means registered/enabled, not proof it ran. Run only when user logged on permits interactive UI; Run whether user logged on or not generally runs noninteractively. Check history, Last Run Result, power conditions, trigger, action path and account. Disable prevents future triggers but does not necessarily stop an already running process. End running instance if appropriate.

Local Users and Groups: create users, assign membership via Member Of or group Members. Check Names resolves identities. Group membership can require a new sign-in/token or connection to take effect. Verify effective permissions independently.

[Management lab](../windows-management-part-ii/README.md)

## 7. Ubuntu installation

Hyper-V host runs guest VM; VHDX = virtual disk; ISO = installation media; virtual switch = network connectivity. Generation 1 uses legacy BIOS; Generation 2 uses UEFI. Linux Secure Boot may require Microsoft UEFI Certificate Authority template; lab had Secure Boot disabled. Avoid disabling security unnecessarily.

GRUB = bootloader; kernel = OS core; initrd/initramfs = initial RAM filesystem for early boot. ESP = EFI System Partition. ext4 = Linux filesystem. /dev/sda = example disk, /dev/sda1 = first partition; actual naming varies.

Lab: original Ubuntu 22.04.1 ISO produced GRUB can't allocate initrd. Memory changes, safe graphics and boot order did not resolve. Replacing media with 22.04.5 succeeded. Exact root cause unconfirmed. SHA-256 verifies downloaded image against trusted expected hash; matching hash does not prove compatibility. Disconnect ISO after installation, boot from virtual disk, verify login. Erase disk option destroys data on selected disk.

[Ubuntu installation lab](../ubuntu-installation-hyper-v/README.md)

## 8. Linux commands and permissions

| Bash command | Function |
|---|---|
| pwd | Current working directory |
| ls -la | Detailed listing including hidden files |
| cd /etc / cd ~ / cd .. | Absolute path / home / parent |
| touch file | Create empty file if absent or update timestamps |
| echo text > file / >> file | Overwrite / append |
| cat file | Display file |
| cp source destination | Copy |
| mv source destination | Move or rename |
| rm file | Delete |
| mkdir / rmdir | Create / remove empty directory |
| rm -rI directory | Recursive removal with confirmation for recursive operation; destructive |
| grep pattern file | Search text |
| ip a | Network interface/address information |
| ip route | Routing table |
| whoami / id | Identity / UID, GID, groups |
| sudo adduser charlie | Create user (Ubuntu interactive tool) |
| su - charlie | Switch to Charlie with login environment |
| exit | Exit shell or return to previous identity |
| sudo userdel charlie | Delete account; home/files may remain |
| sudo userdel -r charlie | Remove account and home/mail spool; other owned files may remain |
| chmod 640 file | Set permissions |
| chown user:group file | Change ownership (authorized/elevated as needed) |
| stat file | Detailed metadata |

/etc/passwd = account metadata, UID/GID/home/shell; /etc/shadow = restricted password hashes and aging; /etc/group = group records; /etc/skel = new-home templates; /home = user homes; /root = root home. root UID 0. sudo runs authorized elevated commands; su switches identity.

Permissions: r=4, w=2, x=1; three groups: owner, group, others.
- 755 = rwxr-xr-x
- 750 = rwxr-x---
- 644 = rw-r--r--
- 640 = rw-r-----
- 700 = rwx------
- 600 = rw-------
- chmod u+x file adds owner execute; chmod o-rwx removes others' permissions; -R recursively applies.
- File r = read contents, w = modify, x = execute. Directory r = list names, w = create/delete/rename entries (normally with x), x = traverse/search.
- A readable file inside a directory without traverse permission can still be inaccessible. Charlie's home was 750; copy failed for an unrelated user. Ordinary users cannot chmod another user's file merely because it is readable.
- A newly created copy usually belongs to the copying user; source ownership remains. mv within filesystem generally preserves ownership.
- After userdel, old files may show numeric UID/GID (1001 in lab) because names no longer resolve.
- Avoid chmod 777 or recursive broad access as a routine fix. The lab's deliberately broad permission change demonstrated behavior, not best practice.
- ls -ld directory inspects directory itself; ls -l directory lists contents.

[Ubuntu command line lab](../ubuntu-command-line/README.md)

## 9. Sharing and backup

Supplemental review based on prior file-sharing and backup exercises; no standalone README for these labs was listed in the repository index.

UNC: \\server\share. SMB usually TCP 445. Network discovery is not required for direct UNC access when connectivity, SMB and authorization work. Share permissions apply to network access, NTFS applies locally and remotely. Effective network access is the intersection of share and NTFS permissions, considering group memberships and deny entries. Example: Share Read + NTFS Modify = Read over network; Share Full Control + NTFS Read = Read. Local access ignores share permissions.

| NTFS permission | Typical ability |
|---|---|
| Read | Read files and attributes |
| Write | Create/write data, not automatically delete |
| Read & execute | Read/run files and traverse |
| Modify | Read, write, execute and delete |
| Full control | Modify plus change permissions and take ownership rights |

Inherited permissions flow from parent according to inheritance settings. Inspect Security > Advanced > Effective Access and Sharing permissions. Explicit deny generally overrides conflicting explicit allow; explicit versus inherited ACE ordering matters. Deletion can depend on Delete on object OR Delete subfolders and files on parent. A child folder may have different effective permissions. Verify creation, reading, modification and deletion separately using the intended account.

Backup types:
| Type | Copies | Restore |
|---|---|---|
| Full | All selected data | Last full |
| Incremental | Changes since last backup of any type | Full + every subsequent incremental |
| Differential | Changes since last full | Full + latest differential |

3-2-1: three copies, two media types, one offsite; consider offline/immutable copy. File History backs up supported personal folders; system image captures system state/volumes; restore point is not a file backup. RPO = tolerable data loss measured in time; RTO = target time to restore service. Test restores. For backup to network folder, ensure destination reachable and account has appropriate create/write/delete permissions as required by workflow.

## 10. Remote Desktop

RDP TCP 3389 by default (may also use UDP 3389); SSH TCP 22; Telnet TCP 23 plaintext. Windows Home typically cannot host built-in RDP sessions but can act as client.

Enable Remote Desktop on target; authorize intended user (Remote Desktop Users group or appropriate admin rights), verify applicable logon rights and firewall, network reachability, NLA and credentials. NLA authenticates before full desktop session. Use mstsc, hostname or IP. Test-NetConnection host -Port 3389 checks TCP reachability, not authorization. Run hostname and ipconfig inside remote session to verify destination. Disconnect usually leaves session running; sign out ends it.

Self-signed certificate warning: untrusted issuer and/or name mismatch can occur. Independently verify target certificate thumbprint via trusted method before accepting in authorized lab. Never blindly ignore unexpected certificate warning. Do not expose RDP directly to internet; use approved secure access.

[Remote Desktop lab](../windows-remote-desktop/README.md)

## 11. System Restore

System Protection must be enabled for restore points; allocated space limits retention. Create restore point before risky system changes. System Restore rolls back monitored OS state, Registry, drivers and applications; generally preserves personal documents. It is not a substitute for backups.

Actual lab outcomes: desktop text file remained and contents readable with CMD type; RestoreTestUser and RestoreTestGroup disappeared; Telnet Client reverted to disabled. Undo System Restore option was available but not executed. Notepad launch failed, but successful type command proved file readable, not exact application root cause.

| Problem | Appropriate tool |
|---|---|
| Recent driver failure | Driver rollback |
| Recent system change instability | System Restore |
| Windows cannot boot | WinRE / Startup Repair |
| Deleted personal document | File backup / File History |
| Protected system files corrupt | SFC; DISM for component store |
| Reinstall necessary | Reset This PC or installation media after backup |

[System Restore lab](../windows-system-restore/README.md)

## 12. Scripting

Batch (.bat): traditional CMD commands; PowerShell (.ps1): object-oriented automation. Save with correct extension, not .bat.txt or .ps1.txt. Show extensions in Explorer.

Batch lab:
```bat
net use Z: \\DESKTOP-DMDF4ET\ScriptShare
pause
```
PowerShell lab:
```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root "\\DESKTOP-DMDF4ET\ScriptShare" -Persist
pause
```
-Persist creates Windows network mapping rather than only session-local PSDrive. Use net use to inspect mapping; net use Z: /delete to disconnect. If local device name already in use, check existing mapping. If open files warning, save work and close Explorer/windows using Z: before retry. Mapping a drive grants no extra permissions. Review script before running. Execution policy helps prevent unintended script execution; not a complete security boundary. Get-ExecutionPolicy -List displays scopes. PowerShell Get-Help, Get-Command, Get-Process, Get-Service are useful discovery tools. PowerShell pipeline passes objects; CMD generally passes text.

[Windows scripting lab](../windows-scripting/README.md)

## 13. Capstone troubleshooting

Work from lower layers to higher layers; change one thing at a time and retest. Identify problem → establish theory → test theory → plan/implement → verify full functionality/prevent recurrence → document.

| Symptom | Likely next check |
|---|---|
| Restart shortly after every logon | Abort pending restart (shutdown /a), inspect logon-triggered scheduled tasks |
| Adapter missing/unusable | Device Manager, Code 22, virtual switch |
| Adapter enabled but no IP | IPv4/IPv6 protocol bindings, DHCP |
| 169.254.x.x | APIPA; DHCP failure or unavailable lease; no normal routed connectivity |
| Gateway unreachable | Address/mask, local adapter, VLAN/virtual switch, gateway and ICMP |
| Gateway works, external IP fails | Routing/upstream connectivity; ICMP may be filtered |
| External IP works, name lookup fails | DNS server/settings, nslookup |
| DNS works, browser fails | TCP 80/443, proxy, TLS, browser configuration |
| Self-ping works, peer ping fails | Peer path, firewall inbound echo rule/profile/scope |
| Mirror reports insufficient space | Reinspect unallocated space on both disks |
| User cannot be found | Check spelling, target computer/domain, net user and local users; document if absent |
| RDP TCP reachable but sign-in fails | Credentials, user rights, account restrictions, NLA |

Network commands:
```powershell
ipconfig /all
ping 192.168.0.1
ping 8.8.8.8
nslookup google.com
Test-NetConnection www.google.com -Port 443
curl.exe -I https://www.google.com
netsh winhttp show proxy
Get-NetConnectionProfile
Get-Date
Test-NetConnection 192.168.0.102 -Port 3389
```
Capstone: logon-triggered restart task disabled; network adapter and protocol bindings restored; APIPA changed to valid DHCP lease (192.168.0.100/24, gateway .1); TCP 80/443 succeeded despite browser failure; separate user LAN proxy caused Edge failure and disabling it restored browsing. WinHTTP proxy and user LAN proxy are distinct. Schannel revocation error was separately observed; exact cause unconfirmed. Do not permanently disable TLS certificate checking. Public firewall profile was active; scope inbound ICMPv4 echo rule appropriately instead of turning firewall off. RDP verified to Windows 10 and 60 MB mirror verified healthy. Jim account absence was an evidence limitation, not a successful account repair.

| Port/protocol | Purpose |
|---|---|
| 20/21 TCP | FTP data/control (classic active FTP) |
| 22 TCP | SSH/SFTP |
| 23 TCP | Telnet |
| 25 TCP | SMTP |
| 53 UDP/TCP | DNS |
| 67/68 UDP | DHCP server/client |
| 80 TCP | HTTP |
| 110 TCP | POP3 |
| 123 UDP | NTP |
| 143 TCP | IMAP |
| 443 TCP | HTTPS (HTTP/3 uses UDP) |
| 445 TCP | SMB |
| 3389 TCP/UDP | RDP |

ICMP ping does not use a TCP/UDP port. DHCP DORA = Discover, Offer, Request, Acknowledge. DNS resolves names, DHCP leases configuration, gateway routes off-subnet. /24 = 255.255.255.0; 127.0.0.1 = loopback; private IPv4 ranges 10/8, 172.16/12, 192.168/16.

[Recovery capstone](../windows-recovery-capstone/README.md)

## 14. Practice questions

Original practice questions, not actual exam items. Expand for answers.

<details><summary>1. A PC boots only in Safe Mode. What should you investigate?</summary>

Recent drivers, services and startup programs; use logs and targeted rollback.

</details>

<details><summary>2. Which console shows Code 22?</summary>

Device Manager; device is disabled.

</details>

<details><summary>3. Which command checks protected Windows files?</summary>

sfc /scannow, elevated.

</details>

<details><summary>4. Which hive stores current user settings?</summary>

HKEY_CURRENT_USER.

</details>

<details><summary>5. What happens when you import a Registry export?</summary>

It merges the exported settings; it does not necessarily remove values added afterward.

</details>

<details><summary>6. What is Event 4625?</summary>

Failed logon. Inspect status, substatus, account, source and logon type.

</details>

<details><summary>7. What differentiates DACL and SACL?</summary>

DACL controls access; SACL configures auditing.

</details>

<details><summary>8. Why might 4663 show activity when no user edited the file?</summary>

Background software may read the object; examine process and accesses.

</details>

<details><summary>9. Two 100 GB disks are mirrored. What is nominal usable capacity?</summary>

100 GB before overhead. RAID 1 duplicates data.

</details>

<details><summary>10. DiskPart reports zero free but Explorer shows 85 MB free. Contradiction?</summary>

No. Unallocated disk space differs from filesystem free space.

</details>

<details><summary>11. Which command zeroes addressable disk sectors?</summary>

DiskPart clean all. Destructive and not executed in the lab.

</details>

<details><summary>12. A scheduled task is Ready. Does that prove execution?</summary>

No; inspect history, trigger and last run result.

</details>

<details><summary>13. What is chmod 750?</summary>

Owner rwx, group r-x, others ---.

</details>

<details><summary>14. A file is 644 but its parent directory is 750. Can unrelated users read it?</summary>

Not via that directory without execute/traverse permission.

</details>

<details><summary>15. Why does a deleted user's file show numeric UID?</summary>

Ownership persists; account name no longer resolves.

</details>

<details><summary>16. What is the difference between > and >>?</summary>

Overwrite versus append.

</details>

<details><summary>17. Share Read and NTFS Modify: effective remote permissions?</summary>

Read, assuming no other applicable permissions or denies.

</details>

<details><summary>18. What permission generally permits editing and deleting a file?</summary>

NTFS Modify; parent delete-child rights can also affect deletion.

</details>

<details><summary>19. Which backup requires the full plus every subsequent incremental?</summary>

Incremental backup chain.

</details>

<details><summary>20. RDP port is reachable but login denied. Next check?</summary>

Account authorization, logon rights, credentials and NLA.

</details>

<details><summary>21. How do you validate an unexpected self-signed RDP certificate?</summary>

Compare thumbprint with independently trusted target information.

</details>

<details><summary>22. What did System Restore do to the lab's newly created local user?</summary>

It removed the account created after the restore point; personal text file remained.

</details>

<details><summary>23. A file fails to open in Notepad but type reads it. What is proven?</summary>

The text is readable; application launch is failing, exact cause unknown.

</details>

<details><summary>24. What does PowerShell New-PSDrive -Persist do?</summary>

Creates a Windows network mapped drive accessible outside PowerShell under the applicable user context.

</details>

<details><summary>25. Z: already in use. What command lists mappings?</summary>

net use. Save/close files and disconnect specific mapping before reusing.

</details>

<details><summary>26. What does APIPA indicate?</summary>

Link-local address assigned when normal DHCP configuration is unavailable.

</details>

<details><summary>27. IP ping works but hostnames fail. Which tool next?</summary>

nslookup; inspect DNS configuration.

</details>

<details><summary>28. TCP 443 works but browser times out. What remains possible?</summary>

Proxy, TLS/certificate, browser or application-layer issue.

</details>

<details><summary>29. Windows can ping itself but peer cannot ping it. What next?</summary>

Check peer connectivity and inbound ICMP firewall rule, profile and scope.

</details>

<details><summary>30. Why did the newer Ubuntu ISO solve the lab problem without proving root cause?</summary>

A workaround succeeded; it did not isolate the precise original failure.

</details>

## Official reference starting points

- [Microsoft Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Windows security auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/security-auditing-overview)
- [Ubuntu documentation](https://documentation.ubuntu.com/)
- [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html)

[Back to labs](../README.md)
