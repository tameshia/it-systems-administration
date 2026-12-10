# Windows 11 System Recovery & Multi-Layer Troubleshooting Capstone

[← Back to IT Systems Administration Labs](../README.md)

## Overview

Recovered a deliberately misconfigured Windows 11 Hyper-V training VM without reinstalling Windows. The project required restoring normal startup, browser access, inbound connectivity, local security settings, mirrored storage and remote administration. I used hypothesis-driven troubleshooting, tested individual layers and validated outcomes rather than assuming that a configuration change resolved every symptom.

## Environment

| Component | Configuration |
|---|---|
| Repaired VM | wsbw11, Windows 11, 192.168.0.100/24 after DHCP recovery |
| Peer VM | ws1w10, Windows 10, 192.168.0.102/24 |
| Gateway / DHCP server | 192.168.0.1 |
| Tools | WinRE, BCDEdit, System Configuration, Task Scheduler, Device Manager, Local Security Policy, Disk Management, PowerShell, Command Prompt, Edge |

## Results

| Objective | Outcome |
|---|---|
| Normal startup | Windows desktop reached |
| Internet access | Google loaded in Edge over HTTPS |
| Inbound ping | Four replies from Windows 11 to a Windows 10 initiated ping; zero loss |
| Password complexity | Built-in policy verified enabled |
| Login-screen shutdown | Shutdown functionality verified in assignment evidence |
| Mirrored storage | Healthy 60 MB NTFS mirror on disks 3 and 4 |
| Remote Desktop | Authenticated session from Windows 11 to Windows 10 |

## 1. Startup recovery and recurring reboot

The initial scenario identified BCD and System Configuration as possible sources of startup failure. Normal desktop access was restored without reinstalling Windows. Exact initial BCD values and repair commands are not reproduced here because they have not been independently verified in the available evidence.

After login, repeated restarts interfered with troubleshooting. Task Scheduler revealed an enabled task named Reboot, triggered at student logon, executing:

```cmd
shutdown /r /f /t 120
```

The switches request a restart, force applications to close and set a 120-second countdown. The delay was in the command itself, not necessarily in the task trigger. The task was disabled, and its state was verified using:

```cmd
schtasks /query /tn "\Reboot" /fo LIST /v
```

Observed status: Disabled; next run time: N/A; last result: 0. A pending shutdown can be aborted with shutdown /a (reference command). Disabling a task prevents future triggers but does not necessarily cancel a shutdown already scheduled.

### Screenshot evidence

**Normal startup**

![Normal startup](screenshots/01-desktop.png)

**Logon trigger**

![Logon trigger](screenshots/02-reboot-trigger.png)

**Shutdown command**

![Shutdown command](screenshots/03-reboot-action.png)

**Task query**

![Task query](screenshots/04-reboot-disabled.png)

## 2. Account discrepancy

The scenario named a user called Jim. I inspected local accounts and profile directories:

```cmd
net user
net user Jim
dir C:\Users /a
```

The named account was not found (NET HELPMSG 2221), and no corresponding profile directory was listed. I used the existing student account rather than creating an unnecessary account. The reason for the discrepancy is unknown.

### Screenshot evidence

**Missing account**

![Missing account](screenshots/05-local-accounts.png)

**Profile inspection**

![Profile inspection](screenshots/06-profile-directories.png)

## 3. Restore the network adapter and protocol bindings

Initially ipconfig /all displayed only global Windows IP configuration, with no Ethernet section. Device Manager showed the Microsoft Hyper-V Network Adapter disabled (Code 22). Enabling it changed the device status to working properly, but ipconfig still did not list Ethernet.

Network Connections showed Ethernet enabled. Its properties revealed that IPv4, IPv6, Client for Microsoft Networks and File and Printer Sharing were unchecked. These bindings were enabled. Ethernet then appeared in ipconfig /all, initially with a tentative APIPA address of 169.254.158.113 and no gateway.

A subsequent inspection confirmed a DHCP lease:

| Field | Observed value |
|---|---|
| IPv4 | 192.168.0.100 |
| Subnet mask | 255.255.255.0 |
| Gateway | 192.168.0.1 |
| DHCP server | 192.168.0.1 |
| DNS server | 168.63.129.16 |

APIPA is a link-local fallback, not evidence of successful DHCP. The transition to a leased address and gateway confirmed recovery of IPv4 configuration. Client for Microsoft Networks and file sharing are not prerequisites for basic IP connectivity; enable only bindings needed by the intended role.

### Screenshot evidence

**Code 22**

![Code 22](screenshots/07-adapter-disabled.png)

**Working device**

![Working device](screenshots/08-adapter-enabled.png)

**Disabled protocols**

![Disabled protocols](screenshots/09-bindings-before.png)

**Enabled protocols**

![Enabled protocols](screenshots/10-bindings-after.png)

**Tentative link-local address**

![Tentative link-local address](screenshots/11-apipa.png)

**DHCP lease**

![DHCP lease](screenshots/12-dhcp.png)

## 4. Layered connectivity and browser troubleshooting

```cmd
ping 192.168.0.1
ping 8.8.8.8
nslookup google.com
```

Gateway and external IP tests each returned four replies with zero loss. External latency averaged 14 ms. DNS returned IPv4 and IPv6 records. The DNS server label Unknown did not prevent successful resolution.

Edge nevertheless timed out. Further PowerShell tests isolated transport from application behavior:

```powershell
Test-NetConnection www.google.com -Port 443
Test-NetConnection www.google.com -Port 80
curl.exe -I --max-time 30 http://www.google.com
curl.exe -I --max-time 30 https://www.google.com
sc.exe query CryptSvc
sc.exe qc CryptSvc
netsh winhttp show proxy
Get-Date
```

Both TCP tests succeeded. HTTP returned 200 OK. HTTPS curl reported Schannel error 0x80092013 (revocation check unavailable); a best-effort revocation retry and a separate Microsoft HTTPS request timed out. Cryptographic Services was running with demand-start configuration. WinHTTP reported direct access, but Internet Properties revealed a separate enabled LAN proxy at 10.5.4.1:80.

Disabling the manual LAN proxy restored Edge browsing; Google loaded over HTTPS. This supports the proxy configuration as a cause of the browser failure. The exact cause of the independent curl certificate/revocation failure was not established, and curl HTTPS was not shown succeeding afterward. Certificate validation was not permanently disabled.

### Screenshot evidence

**Gateway reachability**

![Gateway reachability](screenshots/13-gateway-ping.png)

**External IP reachability**

![External IP reachability](screenshots/14-external-ping.png)

**DNS resolution**

![DNS resolution](screenshots/15-dns.png)

**Edge failure**

![Edge failure](screenshots/16-browser-timeout.png)

**Transport test**

![Transport test](screenshots/17-tcp-443.png)

**Schannel error**

![Schannel error](screenshots/18-tls-error.png)

**Manual LAN proxy**

![Manual LAN proxy](screenshots/19-proxy-before.png)

**Disabled manual proxy**

![Disabled manual proxy](screenshots/20-proxy-after.png)

**HTTPS browsing**

![HTTPS browsing](screenshots/21-browser-success.png)

## 5. Restore inbound ICMP connectivity

Windows 11 successfully pinged its own address, but Windows 10 initially received timeouts when pinging 192.168.0.100. Both VMs were on the same IPv4 subnet.

```powershell
Get-NetConnectionProfile
```

The repaired VM used the Public profile. Windows Defender Firewall inbound rules showed disabled echo-request rules. The IPv4 File and Printer Sharing (Echo Request - ICMPv4-In) rule was inspected for Private/Public profile applicability and local-subnet remote scope. After the firewall correction, Windows 10 successfully pinged Windows 11 with four replies and zero loss.

A self-ping does not establish peer reachability. Use narrowly scoped inbound rules rather than disabling the firewall. IPv6 echo rules are not required for an IPv4 ping.

### Screenshot evidence

**Inbound timeout**

![Inbound timeout](screenshots/22-peer-ping-failure.png)

**Public profile**

![Public profile](screenshots/23-firewall-profile.png)

**Local subnet scope**

![Local subnet scope](screenshots/24-firewall-scope.png)

**Zero packet loss**

![Zero packet loss](screenshots/25-peer-ping-success.png)

## 6. Local security policy

Local Security Policy > Account Policies > Password Policy showed Password must meet complexity requirements enabled. The policy was verified, not newly enabled at this stage. Built-in Windows complexity uses character categories and does not guarantee a special character in every password. Login-screen shutdown functionality was also verified; the relevant policy is Shutdown: Allow system to be shut down without having to log on.

### Screenshot evidence

**Complexity enabled**

![Complexity enabled](screenshots/26-password-policy.png)

**Login screen power options**

![Login screen power options](screenshots/27-login-shutdown.png)

## 7. Mirrored storage

Disk Management initially showed disks 3 and 4 as online basic disks, each with 100 MB unallocated. The first mirrored-volume attempt failed for insufficient space. Both disks had converted to dynamic disks and subsequently displayed 68 MB unallocated each. The precise reserved-space breakdown was not measured.

A second attempt used a 60 MB mirrored volume, NTFS, label Mirrored Data and drive F:. Both members showed Healthy, with 8 MB unallocated on each disk. The volume list reported Mirror, Dynamic, NTFS, 60 MB capacity and 48 MB free (80%).

RAID 1 duplicates data rather than adding the capacities together. Free space inside the formatted volume is distinct from unallocated disk space. Mirroring is redundancy, not backup. Dynamic disks were used for this legacy lab requirement; evaluate modern supported storage alternatives for new production deployments.

### Screenshot evidence

**Basic disks**

![Basic disks](screenshots/28-disks-before.png)

**Reduced available capacity**

![Reduced available capacity](screenshots/29-dynamic-disks.png)

**Healthy mirror**

![Healthy mirror](screenshots/30-mirror-success.png)

## 8. Remote Desktop validation

```powershell
Test-NetConnection 192.168.0.102 -Port 3389
```

TcpTestSucceeded was True, with source 192.168.0.100. An RDP connection was then established to Windows 10. Running hostname inside the authenticated session returned DESKTOP-DMDF4ET. The remote connection bar displayed 192.168.0.102.

### Screenshot evidence

**TCP 3389**

![TCP 3389](screenshots/31-rdp-port.png)

**Remote hostname**

![Remote hostname](screenshots/32-rdp-session.png)

## Lessons learned

- Verify each layer independently: device, protocol binding, addressing, gateway, DNS, transport and application.
- Successful TCP connectivity does not prove TLS or application success.
- WinHTTP proxy settings and user LAN proxy settings can differ.
- Check the active firewall profile and scope before modifying rules.
- Reinspect disk capacity after conversion rather than repeating a failed allocation.
- Preserve evidence and avoid unnecessary account creation or unsupported root-cause claims.

## Screenshot evidence

The 32 uploaded screenshots are embedded in the relevant sections above. See the [screenshot inventory](screenshots/README.md) for the complete file list.

## Review questions

<details><summary>Why did the VM restart repeatedly after login?</summary>

A logon-triggered scheduled task executed shutdown /r /f /t 120. Disabling it prevented subsequent triggers.

</details>
<details><summary>Why did enabling the network adapter not immediately restore IP configuration?</summary>

The IPv4 and IPv6 protocol bindings were also disabled. Device availability alone is insufficient.

</details>
<details><summary>What does an APIPA address indicate?</summary>

Windows has assigned a link-local IPv4 address, typically when DHCP configuration is unavailable. It does not establish normal routed connectivity.

</details>
<details><summary>Why can port 443 succeed while a browser fails?</summary>

A TCP connection does not validate TLS, certificate revocation, proxy behavior or HTTP responses.

</details>
<details><summary>Why did WinHTTP show no proxy while Edge had a proxy configured?</summary>

Different Windows networking APIs and applications can use different proxy configurations.

</details>
<details><summary>Why did the peer ping fail despite successful self-ping?</summary>

Self-ping does not test inbound traffic from another host. Firewall profile and echo-request rules must be considered.

</details>
<details><summary>Why is a 60 MB mirror not a 120 MB volume?</summary>

Each member stores a copy of the same logical data.

</details>
<details><summary>Does a successful TCP 3389 test prove RDP authentication?</summary>

No. An authenticated session and remote hostname verification provide stronger evidence.

</details>

## References

- [Microsoft Learn — Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn — Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Microsoft Learn — Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/)
- [Microsoft Learn — Disk Management](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/overview-of-disk-management)
- [Microsoft Learn — Password must meet complexity requirements](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements)

[← Back to IT Systems Administration Labs](../README.md)
