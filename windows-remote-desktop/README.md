# Windows Remote Desktop Administration and Certificate Security Validation

[← Back to IT Systems Administration Labs](../README.md)

## Project Overview

I configured a Windows 10 VM for remote administration, connected from a Windows 11 VM, investigated an untrusted RDP certificate, independently compared certificate thumbprints, and verified the resulting remote session.

**Environment:** Hyper-V training environment, ws1w10 (remote), ws1w11 (client)  
**Tools:** Windows Settings, Command Prompt, Remote Desktop Connection, Certificates (Local Computer)  
**Topics:** RDP, IPv4, access control, PKI, certificate validation, troubleshooting

### Learning objectives

- Configure and validate remote graphical access.
- Identify the destination IP address and distinguish it from the gateway.
- Explain authentication, encryption, and certificate trust.
- Independently compare the presented certificate with the remote computer's certificate.
- Distinguish a disconnected interactive session from a stopped VM.

### Evidence and scope

Eight screenshots were captured during the exercise. All eight uploaded PNG files are embedded in their corresponding sections below. The original course assignment is not republished. Group membership changes, firewall failure simulations, and attacks were discussed, not performed.

## Part 1 — Enable Remote Desktop

On Windows 10, I opened **Settings → System → Remote Desktop** and enabled Remote Desktop. The settings page displayed hostname **DESKTOP-DMDF4ET** and the toggle was On.

![Remote Desktop enabled on Windows 10](screenshots/01-remote-desktop-enabled.png)

**Security rationale:** Disable unnecessary services to reduce attack surface (least functionality). RDP uses TCP 3389 by default and modern implementations can also use UDP 3389. A successful session requires network reachability, an available host, permitted firewall traffic, valid credentials and applicable remote-logon rights.

### Authorization and least privilege

Organizational approval is distinct from technical authorization. An approved standard user can typically be added to **Remote Desktop Users** while retaining membership in **Users**; administrative membership is unnecessary. Effective logon rights and deny policies still apply. No membership change or firewall rule test was performed here.

## Part 2 — Network configuration

On the remote VM, I ran:

```cmd
ipconfig
```

| Property | Observed value |
| --- | --- |
| IPv4 address | 192.168.0.102 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.0.1 |
| Network address (derived) | 192.168.0.0/24 |

![Remote VM IP configuration](screenshots/02-remote-vm-ip-configuration.png)

The destination was the VM's IPv4 address, not its default gateway. The client address was not independently recorded.

```mermaid
flowchart LR
    A["Windows 11 client"] -->|"RDP · port 3389"| B["Windows 10 remote VM · 192.168.0.102"]
```

**Neighborhood analogy:** The IP address is a house address, the subnet mask defines neighborhood boundaries, and the gateway is the exit to other neighborhoods. Hosts on the same local subnet can normally communicate directly using ARP and Ethernet without routing through the gateway. This is a conceptual explanation, not a packet capture.

## Part 3 — Certificate investigation

From Windows 11, I opened Remote Desktop Connection (`mstsc.exe`) and connected to `192.168.0.102`. The client warned that the remote computer's identity could not be verified because its certificate was not from a trusted certifying authority.

![RDP certificate warning](screenshots/03-rdp-certificate-warning.png)

Rather than immediately accepting the warning, I opened **View certificate** and examined the General, Certification Path and Details tabs.

| Property | Observed value |
| --- | --- |
| Subject | DESKTOP-DMDF4ET |
| Issuer | DESKTOP-DMDF4ET |
| Valid from | August 9, 2026 |
| Valid until | February 8, 2027 |
| Public key | RSA, 2048 bits |
| Enhanced Key Usage | Server Authentication |
| Certification path | Single untrusted certificate |

![Certificate subject, issuer and validity](screenshots/04-rdp-certificate-details.png)

![Single untrusted certification path](screenshots/05-rdp-certification-path.png)

The matching subject and issuer and single-certificate path support identification as a self-signed certificate. It was within its validity period at the time of the lab; the reported issue was trust, not expiration.

A certificate binds an identity to a public key and supports authentication and encrypted connection establishment. Encryption alone does not prove the peer's identity. A self-signed certificate can support encryption but lacks a trusted certification path unless trust is separately established. An unverified peer could potentially impersonate the intended host; no attack was observed or simulated.

**Identification analogy:** A government-issued ID has an independently recognized issuer; a self-issued ID requires independent verification before it is relied upon.

## Part 4 — Independent certificate verification

I captured the thumbprint from the certificate presented on Windows 11. Using the separate Hyper-V connection to Windows 10, I opened `certlm.msc`, inspected the Remote Desktop certificate in the local computer store, and compared its thumbprint.

| Source | Thumbprint |
| --- | --- |
| Windows 11 presented certificate | `3de0b1e78040949b08f8a64d8370946cb0279672` |
| Windows 10 local certificate | `3de0b1e78040949b08f8a64d8370946cb0279672` |

| Client certificate | Remote VM certificate |
| --- | --- |
| ![Client thumbprint](screenshots/06-rdp-client-certificate-thumbprint.png) | ![Remote thumbprint](screenshots/07-rdp-remote-certificate-thumbprint.png) |

**Result: exact match.** This provides strong evidence that the presented certificate matches the expected certificate independently inspected on the remote VM. The 40-character Windows thumbprint is consistent with SHA-1; this does not establish the certificate's signature algorithm. A thumbprint is not a private key.

Manual verification does not update the Windows trust store or turn a self-signed certificate into a CA-issued certificate. No root certificate installation was part of this workflow. In production, unexpected warnings should be investigated and resolved according to organizational policy; use approved certificates and trusted verification channels.

## Part 5 — Establish and validate the session

After the independent comparison, I proceeded with the connection in the controlled training environment. The final screenshot shows the RDP connection bar on ws1w11 and these commands inside the remote session:

```text
Microsoft Windows [Version 10.0.19045.6456]
C:\Users\student>hostname
DESKTOP-DMDF4ET

C:\Users\student>ipconfig
IPv4 Address . . . . . . . . . . : 192.168.0.102
Subnet Mask  . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : 192.168.0.1
```

![Successful RDP session and original console disconnection](screenshots/08-successful-rdp-session.png)

The connection bar, hostname and network configuration confirm access to the intended Windows 10 VM. No packet capture or negotiated cipher inspection was performed.

## Troubleshooting — Original console disconnected

The original ws1w10 Virtual Machine Connection reported that another user connected, while its status remained **Running**. The new RDP session remained active. This is consistent with Windows desktop interactive-session restrictions and possibly Hyper-V Enhanced Session Mode; the exact session mode was not independently confirmed.

| Symptom | Check |
| --- | --- |
| Connection fails | Confirm host availability, destination address and network reachability |
| RDP port unreachable | Check RDP service and applicable firewall rules; do not disable the firewall indiscriminately |
| Credentials rejected | Check account identity, credentials and remote-logon rights |
| Certificate warning | Inspect subject, issuer, validity, chain and independently verify the expected certificate |
| Original console disconnects | Check VM power state and active session before assuming a crash |

These are troubleshooting recommendations, not additional tests.

## Screenshot inventory

All eight screenshots are available under `screenshots/` and embedded in the relevant sections above.

| Filename | Evidence |
| --- | --- |
| 01-remote-desktop-enabled.png | RDP enabled and hostname |
| 02-remote-vm-ip-configuration.png | Original ipconfig output |
| 03-rdp-certificate-warning.png | Untrusted issuer warning |
| 04-rdp-certificate-details.png | Subject, issuer and validity |
| 05-rdp-certification-path.png | Single untrusted certificate |
| 06-rdp-client-certificate-thumbprint.png | Presented certificate fingerprint |
| 07-rdp-remote-certificate-thumbprint.png | Independently inspected fingerprint |
| 08-successful-rdp-session.png | Active session and original console disconnection |

## Security Takeaways

- Apply least functionality, least privilege and defense in depth.
- Verify identity before accepting trust; do not install unverified roots.
- Avoid exposing RDP directly to the public internet; use approved VPN or RD Gateway access, restricted firewall rules, MFA where supported and security updates.
- Validate results with independent evidence and distinguish observations from hypotheses.

**Verify first. Trust second.**

## Review Questions

1. Why is RDP disabled by default?
2. Which group typically grants standard users remote desktop access?
3. Can group membership override a blocked firewall connection?
4. What protocol and default port does Remote Desktop use?
5. What additional conditions are required for remote access?
6. Which ipconfig value identifies the destination VM?
7. Do same-subnet hosts normally require the default gateway?
8. Can an encrypted connection have an unverified peer?
9. Why did the self-signed certificate trigger a warning?
10. Should an unverified certificate be immediately installed in the root store?
11. When is an authorized trust configuration change appropriate?
12. Does a matching thumbprint automatically update the trust store?
13. What did the independent comparison establish?
14. Why might the original console disconnect while the VM remains running?

<details>
<summary><strong>Review answers</strong></summary>

1. Reduce unnecessary remote access and attack surface.
2. Remote Desktop Users, subject to applicable logon policies.
3. No; network access and user authorization are separate controls.
4. RDP, port 3389 (TCP and optionally UDP).
5. Reachability, available host, firewall permission, valid credentials and remote-logon rights.
6. IPv4 address: 192.168.0.102 in this lab.
7. No, assuming normal local network connectivity.
8. Yes. Encryption and identity verification are distinct.
9. Its single-certificate path did not lead to a trusted root.
10. No. Independently verify and follow security procedures.
11. After independent verification and appropriate approval, using the correct trust mechanism.
12. No. Manual comparison does not change system trust settings.
13. The presented certificate matched the independently inspected certificate.
14. The new interactive connection likely displaced the original session; the VM remained running.

</details>

## References

- [Microsoft Learn — Remote Desktop clients and access](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access)
- [Microsoft Learn — ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Microsoft Learn — mstsc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mstsc)
- [Microsoft Learn — Certificate stores](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/certificate-stores)
- [Microsoft Learn — Hyper-V enhanced session mode](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/learn-more/use-local-resources-on-hyper-v-virtual-machine-with-vmconnect)

[← Back to IT Systems Administration Labs](../README.md)
