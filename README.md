# AZ-802 Windows Server Hybrid Lab

A hands-on Windows Server 2025 homelab built to develop and demonstrate practical skills in identity, virtualization, remote administration, networking, storage, security, troubleshooting, and hybrid infrastructure.

The repository is aligned with AZ-802 subject areas, but it is designed as a professional systems-engineering portfolio rather than an exam-notes repository. Every completed lab records the architecture, implementation commands, validation evidence, troubleshooting process, limitations, and next steps.

## Current Status

**29 November 2026 — LAB-NET-01 completed.** SW01 is commissioned and MGMT01 manages both standalone Hyper-V hosts. Cross-host VLAN 50 ICMP and ARP, VLAN 51 isolation, and recovery on VLAN 50 were validated. See the [lab report](labs/02-dns/LAB-NET-01.md) and [current network architecture](docs/network.md).

The core infrastructure milestone was completed on 4 October 2026. The `FILE01` file-services foundation was completed and validated on 6 October 2026; read-only positive/negative access, hard-quota exhaustion, ABE, and cleanup were validated on 11 October, followed by DFS Namespace/GPP integration and cleanup on 12 October. The `CLIENT01` Windows 11 Enterprise deployment and domain-integration lab was completed and validated on 10 October 2026. The Lab 03 Group Policy practical block was completed and validated on 11 October 2026, including positive and negative tests and cleanup. The `VPN01` RRAS/SSTP and NPS block was completed and validated on 14 October 2026 with positive and negative NPS authorization, certificate trust, routed SMB proof, and cleanup of the temporary test route and session.

| Component | Current state |
|---|---|
| `HV-HOST01` | Windows Server 2025 Datacenter Core; Hyper-V, Windows Admin Center gateway, and Server Core App Compatibility installed |
| Host storage | Kingston A400 120 GB for `C:`; WD SN720 512 GB as `V:` ReFS datastore labelled `HyperV-VMs` |
| `SW01` | TP-Link JetStream T1600G-18TS V2.0 at `192.168.1.17` with VLAN 1 management and tagged VLAN 50 lab traffic |
| Virtual networking | External Hyper-V switch `vSwitch-External`; host management address `192.168.1.10` |
| `DC01` | Windows Server 2025 Standard Core; AD DS, DNS, GC/KDC and PDC Emulator; `192.168.1.11`; external reliable NTP |
| `HV-HOST02` | Windows Server 2025 Core and Hyper-V; `192.168.1.15`; hosts DC02; OS-visible RAM 7.84 GB; inventory complete; driver hardening remains open |
| `DC02` | Windows Server 2025 Standard Core; additional writable AD DS/DNS/GC/KDC; `192.168.1.16`; domain time hierarchy |
| Directory | Forest/domain `ad.petrovicinfra.com`; NetBIOS name `PETROVIC` |
| `MGMT01` | Windows Server 2025 Standard Desktop Experience; domain joined; RSAT and RDP; `192.168.1.13` |
| `FILE01` | Domain-joined file server in the File Servers OU; `192.168.1.12`; dedicated 40 GB dynamic data VHDX; NTFS `D:` volume labelled `Data` |
| `VPN01` | Windows Server 2025 Standard Desktop Experience; `192.168.1.14`; RRAS/SSTP + NPS; domain joined in Member Servers OU |
| `CLIENT01` | Windows 11 Enterprise workstation; `192.168.1.20`; Secure Boot and vTPM; joined to the Standard workstation OU; domain logon, Kerberos, GPO, RDP, file mapping, and SSTP VPN client validation completed |
| Identity | Dedicated standard and privileged accounts, structured OUs, Global and Domain Local security groups; `GG-VPN-Users` controls VPN authorization |
| File services | `\\FILE01\IT`; AGDLP-controlled SMB/NTFS access with RO validation; ABE; FSRM hard-quota exhaustion and screening; VSS restore; Domain V2 DFS Namespace; GPP `I:` → `\\ad.petrovicinfra.com\Shares\IT` |
| Remote access | SSTP on `VPN01`; NPS/RADIUS policy grants `vladimir.petrovic` and denies non-members; routed SMB validation through the VPN completed |
| Policy | Domain password/lockout policy, server/user baselines, and `GPO-DriveMap-IT` tested successfully |

Detailed implementation and validation notes are in:

- [Lab 01: Core Infrastructure Foundation](labs/01-active-directory/README.md)
- [Lab 02: Network Services — RRAS VPN and NPS](labs/02-dns/README.md)
- [LAB-NET-01: SW01 Baseline and 802.1Q Hyper-V Integration](labs/02-dns/LAB-NET-01.md)
- [Lab 03: Group Policy](labs/03-group-policy/README.md)
- [Lab 04: FILE01 File Services](labs/04-file-services/README.md)
- [Lab 05: CLIENT01 Windows 11 Enterprise Domain Integration](labs/05-hyper-v/README.md)

## Architecture — November 2026 Two-Host Network

SW01 connects both standalone Hyper-V hosts through their external vSwitch uplinks. Port `1/0/1` serves HV-HOST02 and `1/0/2` serves HV-HOST01. VLAN 1 carries the existing LAN. Tagged VLAN 50 carries the Alpine test traffic between the two hosts. The [network topology, IP plan and SW01 port map](docs/network.md) document the current layout.

## Architecture — October 2026 HOST01 Foundation

This diagram preserves the original HOST01 foundation. The [November two-host milestone](labs/01-active-directory/README.md#november-2026-addendum--second-dc-ad-resilience-and-windows-time) documents the current DC01/DC02 topology.

```mermaid
flowchart TB
    MAC["MacBook<br/>Browser and RDP client"]
    ROUTER["LAN Gateway<br/>192.168.1.1"]

    subgraph HOST["HV-HOST01 - 192.168.1.10"]
        OS["Windows Server 2025 Datacenter Core<br/>Hyper-V + WAC Gateway<br/>App Compatibility / Explorer"]
        STORAGE["C: Kingston A400 120 GB - Host OS<br/>V: WD SN720 512 GB ReFS - HyperV-VMs"]
        VSW["vSwitch-External"]

        subgraph VMS["Generation 2 virtual machines"]
            DC["DC01 - 192.168.1.11<br/>Windows Server 2025 Standard Core<br/>AD DS + DNS"]
            MGMT["MGMT01 - 192.168.1.13<br/>Windows Server 2025 Standard Desktop<br/>RSAT + RDP"]
            FS["FILE01 - 192.168.1.12<br/>File Server + FSRM + DFS Namespaces<br/>D: Data / \\FILE01\IT"]
            VPN["VPN01 - 192.168.1.14<br/>Windows Server 2025 Standard Desktop<br/>RRAS SSTP + NPS"]
            CLIENT["CLIENT01 - 192.168.1.20<br/>Windows 11 Enterprise<br/>Secure Boot + vTPM"]
        end
    end

    MAC -->|"HTTPS / Windows Admin Center"| OS
    MAC -->|"RDP"| MGMT
    ROUTER --- VSW
    OS --- STORAGE
    OS --- VSW
    VSW --- DC
    VSW --- MGMT
    VSW --- FS
    VSW --- VPN
    VSW --- CLIENT
    MGMT -->|"ADUC / GPMC / DNS Manager / PowerShell"| DC
    DC -->|"AD DS, DNS and Group Policy"| MGMT
    DC -->|"AD DS, DNS and Group Policy"| FS
    DC -->|"AD DS, DNS, NPS authorization"| VPN
    DC -->|"AD DS, DNS, Kerberos and Group Policy"| CLIENT
    MGMT -->|"RSAT / GPMC / SMB administration"| FS
    CLIENT -->|"I: / domain-based DFS UNC / SMB"| FS
    CLIENT -->|"SSTP / TCP 443"| VPN
    VPN -->|"Routed internal access"| FS
```

## Implemented Identity and Policy Model

```mermaid
flowchart LR
    USER["vladimir.petrovic<br/>standard account"]
    GG["GG-IT-Users<br/>Global security group"]
    DL["DL-MGMT01-RDP<br/>Domain Local security group"]
    LOCAL["MGMT01<br/>Remote Desktop Users"]
    RDP["RDP access"]

    USER --> GG --> DL --> LOCAL --> RDP
```

The privileged account is separated from daily-use identity:

```text
adm-vpetrovic
    -> GG-Tier0-Admins
        -> Domain Admins
```

VPN authorization is separate from administrative privilege:

```text
vladimir.petrovic
    -> GG-VPN-Users
        -> NPS policy "VPN01 VPN Connections"
            -> SSTP access

adm-vpetrovic
    -> not a member of GG-VPN-Users
        -> NPS deny
```

The built-in domain Administrator is retained as a recovery account rather than used for routine administration.

## November 2026 Identity-Resilience Milestone

- `HV-HOST02` (Windows Server 2025 Core/Hyper-V, `192.168.1.15`) runs the new writable `DC02` guest (`192.168.1.16`). `DC01` remains on `HV-HOST01` (`192.168.1.10`). Both DCs host AD-integrated DNS, GC and KDC services.
- Both DNS servers resolve the two DC A records and LDAP SRV targets; DNS client redundancy is configured for DC01, DC02, MGMT01, CLIENT01, FILE01 and VPN01. Five AD naming contexts replicate with **0/5 failures in both directions** at the 15 November checkpoint and the 17 November recovery check.
- A controlled **DC01 guest VM outage** validated CLIENT01 DC02 discovery, secure channel, CIFS service-ticket retrieval and access to the existing domain-based DFS share. DC01 was restarted, and outage-related RPC `1722` replication failures were successfully resolved by targeted replication.
- DC01 acts as PDC Emulator and reliable NTP client of `time.cloudflare.com` / `time.windows.com` (Stratum 4). DC02 follows the domain `NT5DS` time hierarchy via DC01 (Stratum 5); both use the Central Europe time zone.
- On 17 November, a full sign-out and new interactive sign-in on CLIENT01 while DC01 was Off succeeded: the standard user received a fresh initial TGT from DC02. DC01 was returned to Running and replication again showed **0/5 failures**. CLIENT01's time zone was corrected to `Central Europe Standard Time`.
- HOST02 inventory is complete: 7.84 GB OS-visible RAM, one reported 8 GB module and two SMBIOS memory slots; DC02 has 2 vCPU, Dynamic Memory 1/2/3 GB and a 60 GB dynamic VHDX (14.94 GB file size at collection time). Test Mode is enabled and physical Secure Boot is disabled.
- **Limits:** full physical-host loss, AD workload replication via Hyper-V Replica, WSFC, FSMO reassignment and supported AD backup/restore remain open in Project 02. HOST02 custom-signed I219-V driver hardening and the cause of the unreported second memory module remain unresolved.
- Detailed validated steps, incidents and rollback context: [Lab 01 — November Addendum](labs/01-active-directory/README.md#november-2026-addendum--second-dc-ad-resilience-and-windows-time).

## Validated Outcomes

- Hyper-V uses the dedicated ReFS datastore for default VM and VHDX paths.
- The external virtual switch preserves host management connectivity and connects the VMs to the LAN.
- `DC01` hosts the `ad.petrovicinfra.com` forest/domain and AD-integrated DNS.
- AD DS, DNS, Netlogon, NTDS, DFSR, SYSVOL, LDAP SRV records, and local DNS dynamic update were validated.
- The WAC/WinRM DNS issue was traced to an IPv6 DNS path through the router, not to the AD DNS zone.
- A WAC remote `dcdiag` warning was isolated to missing delegated Kerberos credentials; the same secure dynamic-update test passed locally on `DC01`.
- `MGMT01` was joined to the domain and configured with RSAT and RDP.
- `GPO-SRV-Management-Baseline` is applied to `MGMT01`.
- `GPO-User-Baseline` is applied to the standard user; Control Panel, Command Prompt, and Run were confirmed blocked.
- RDP access for the standard user works through the documented group-nesting model.
- `FILE01` is domain joined and placed in `OU=File Servers,OU=Servers,OU=PetrovicInfra,...`.
- A dedicated 40 GB dynamic VHDX provides the NTFS `D:` data volume, separate from the guest operating-system disk.
- `\\FILE01\IT` uses `GG-IT-Users`, `GG-Tier0-Admins`, and the `DL-FILE01-IT-RW/RO/FC` resource groups for AGDLP-based SMB and NTFS authorization.
- FSRM enforces a 5 GB hard quota and an active `Executable Files` file screen; a text file was accepted and an executable file was blocked.
- Read-only access allowed reads and denied create, modify, and delete operations. Hard-quota exhaustion rejected writes above 5 GB, and cleanup returned quota usage to `0.01 MB`.
- ABE before/after validation confirmed the intended RW/RO folder visibility; the `IT` share remains `AccessBased`, and temporary test identities and data were removed.
- Shadow Copies are scheduled for `D:` and a Previous Versions restore was completed successfully.
- The Domain V2 namespace `\\ad.petrovicinfra.com\Shares` is Online with root target `\\FILE01.ad.petrovicinfra.com\DFSRoot$`; DFS folder `IT` refers clients to `\\FILE01\IT`.
- `GPO-DriveMap-IT` maps `I:` to `\\ad.petrovicinfra.com\Shares\IT` for members of `GG-IT-Users` through the existing item-level targeting. `CLIENT01` mapping checks and read/write/delete validation passed; final test-file cleanup returned `False`.
- `CLIENT01` runs Windows 11 Enterprise with Secure Boot and vTPM, uses `DC01` for domain services, and is joined to the Standard workstation OU.
- `PETROVIC\vladimir.petrovic` signed in to `CLIENT01`; RDP and a valid Kerberos TGT through `DC01.ad.petrovicinfra.com` were confirmed.
- `GPO-User-Baseline` and `GPO-DriveMap-IT` applied on `CLIENT01`; Command Prompt, Run, and Control Panel were blocked, while `I:` provided working access through the existing AGDLP chain. The initial direct mapping was subsequently changed to the validated DFS UNC.
- Lab 03 validated Security Filtering, Read vs Apply Group Policy, inheritance and precedence, Block Inheritance, Enforced, Loopback Merge/Replace, positive and negative WMI filtering, and `gpresult`/HTML RSoP troubleshooting on `CLIENT01`; normal behavior was restored after cleanup.
- `VPN01` was deployed as a domain member with RRAS/SSTP and NPS, using internal AD DNS and the existing Member Servers OU.
- NPS registration in Active Directory and `GG-VPN-Users` group authorization were validated.
- `PETROVIC\vladimir.petrovic` connected successfully through SSTP and produced NPS Security Event 6272; `PETROVIC\adm-vpetrovic`, which is not in `GG-VPN-Users`, was denied and produced Event 6273.
- `CLIENT01` trusted the lab SSTP certificate, resolved `vpn01.ad.petrovicinfra.com`, and reached the SSTP listener on TCP 443.
- A temporary `/32` route forced FILE01 traffic through the SSTP interface; TCP 445 succeeded with the VPN adapter address as the source.
- The standard user successfully wrote, read, and deleted a test file through `\\ad.petrovicinfra.com\Shares\IT` while the FILE01 route was forced through the VPN.
- The temporary route and test file were removed, the SSTP session was disconnected, and RRAS showed no active connection afterward.

## Repository Roadmap

The [networking lab series](docs/network.md#network-project-status) is **1 of 7 labs complete (14%)**. LAB-NET-01 is validated. Inter-VLAN routing and ACL validation are planned.

| Area | Status | Next evidence |
|---|---|---|
| Core AD domain and CLIENT01 integration | Completed and validated | DC02, replication, DNS redundancy and guest-level failover validated; continue the remaining Project 02 recovery checks |
| Group Policy — Lab 03 | Practical block completed and validated; cleanup confirmed | Preserve the documented scope and filtering behavior in later regression tests |
| File services | `FILE01` foundation, RO/quota/ABE, DFS Namespace/GPP, and cleanup completed and validated | TrueNAS, storage integration, and independent backup remain planned; DFS Replication and HA have not been implemented |
| AD resilience and recovery — Project 02 | In progress; DC02, DNS redundancy, guest-level failover/recovery, replication and time hierarchy tested | Fresh interactive sign-in during DC01 downtime validated on 17 November; FSMO review, site scenarios and supported AD backup/restore remain open |
| Hyper-V operations | In progress; `CLIENT01`, `VPN01` and `DC02` deployments validated | [Planned Replica failover, reverse replication and failback validated](labs/05-hyper-v/README.md#hyper-v-replica--planned-failover-and-failback). Unplanned Failover is next. Export/import and repeatable inventory remain open. |
| Network services and VPN | RRAS/SSTP + NPS block completed and validated | DHCP remains planned; external-router/public-client validation remains separate |
| Security and monitoring | Planned | LAPS, Defender, auditing, Zabbix, and incident exercises |
| Hybrid integration | Planned | Azure Arc and controlled Azure services within budget |
| Backup and disaster recovery | Planned | Measured file, directory, and service restoration |

## Documentation Standards

- Every lab includes prerequisites, architecture, exact commands, validation, troubleshooting, lessons learned, and limitations.
- Results are marked complete only when they have been tested.
- Passwords, tokens, private keys, certificates, public home IP addresses, VM disks, ISO images, and raw sensitive exports are never committed.
- Screenshots are optional supporting evidence; commands and observed outcomes provide the primary technical record.
- This is a homelab. Multiple VMs on one physical host do not demonstrate host-level high availability.

## Next Step

For the networking series, proceed with the inter-VLAN routing lab, followed by ACL policy and validation.

Continue Project 02 with read-only FSMO role review, followed by supported System State/AD recovery and site scenarios. HOST02 inventory and fresh interactive sign-in during DC01 downtime are complete. Review Test Mode/Secure Boot remediation separately. Full physical-host loss and WSFC remain open. The next Project 05 exercise is Hyper-V Replica Unplanned Failover. DHCP and the broader security, monitoring and storage work remain separate roadmap items. The completed FILE01 RO/quota/ABE, DFS, Group Policy and VPN tests remain closed.

