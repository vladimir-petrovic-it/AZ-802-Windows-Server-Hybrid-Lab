# AZ-802 Windows Server Hybrid Lab

A hands-on Windows Server 2025 homelab built to develop and demonstrate practical skills in identity, virtualization, remote administration, networking, storage, security, troubleshooting, and hybrid infrastructure.

The repository is aligned with AZ-802 subject areas, but it is designed as a professional systems-engineering portfolio rather than an exam-notes repository. Every completed lab records the architecture, implementation commands, validation evidence, troubleshooting process, limitations, and next steps.

## Current Status

**24 December 2026 — [Windows Server monitoring](labs/09-security-monitoring/README.md) validated.** Performance counters linked a controlled CPU increase to PID 400 on LAB-SRV01. Mean CPU returned from 50.84% to 0.45% after the worker exited.

**22 December 2026 — [LAB-SRV01 firewall hardening](labs/03-group-policy/README.md#lab-srv01-firewall-and-winrm-hardening) validated and retained.** On the active Domain profile, `MGMT01` retained Kerberos remoting over TCP 5985. The same port became unreachable from `CLIENT01`, and the server logged five dropped SYN packets. Security filtering excluded `VPN01` in the same OU.

**15 December 2026 — Server Core management validated.** `LAB-SRV01` was deployed as a Hyper-V guest, joined to the domain and administered over Kerberos PowerShell remoting from `MGMT01`. The evidence review also recovered the 1 December [Spooler-only JEA validation on MGMT01](labs/01-active-directory/README.md#december-2026-addendum--delegated-service-administration) and the earlier [CLIENT01 Windows LAPS recovery credential check](labs/05-hyper-v/README.md#client01-workstation-administration-and-laps-recovery).

**9 December 2026 — Advanced DNS validated.** The AD-integrated reverse zone and eight static PTR records are in service. Forwarding was verified on the wire, and the temporary conditional forwarder, query policy and DNSSEC test zones were exercised and removed. Both DCs closed with zero AD replication errors. [Advanced DNS implementation and evidence](labs/02-dns/README.md#december-2026-addendum--advanced-dns)

**4 December 2026 — Network ACL validation complete.** LAB-NET-03 verified ICMP and selective TCP filtering on VLAN 50 ingress. Rollback restored traffic and removed the test ACL, its binding and temporary listeners. Inter-VLAN routing, startup readback and DHCP service failover for both reserved test clients also passed. DHCP with an active ACL remains untested. [Network architecture and evidence](docs/network.md)

**1 December 2026 — VM recovery validated.** The disposable Hyper-V Replica guest passed planned and controlled unplanned recovery. Both domain controllers agreed on FSMO ownership, and DC01 System State backup and catalog validation passed on 29 November. [Replica evidence](labs/05-hyper-v/README.md#hyper-v-replica--unplanned-failover-and-planned-failback) · [AD recovery evidence](labs/01-active-directory/README.md#29-november-follow-up--dc01-system-state-backup)

The core infrastructure milestone was completed on 4 October 2026. The `FILE01` file-services foundation was completed and validated on 6 October 2026; read-only positive/negative access, hard-quota exhaustion, ABE, and cleanup were validated on 11 October, followed by DFS Namespace/GPP integration and cleanup on 12 October. The `CLIENT01` Windows 11 Enterprise deployment and domain-integration lab was completed and validated on 10 October 2026. The Lab 03 Group Policy practical block was completed and validated on 11 October 2026, including positive and negative tests and cleanup. The `VPN01` RRAS/SSTP and NPS block was completed and validated on 14 October 2026 with positive and negative NPS authorization, certificate trust, routed SMB proof, and cleanup of the temporary test route and session.

| Component | Current state |
|---|---|
| `HV-HOST01` | Windows Server 2025 Datacenter Core with 20 GB RAM, Hyper-V, Windows Admin Center gateway, and Server Core App Compatibility |
| Host storage | Kingston A400 120 GB for `C:`; WD SN720 512 GB as `V:` ReFS datastore labelled `HyperV-VMs` |
| `SW01` | TP-Link JetStream T1600G-18TS V2.0 at `192.168.1.17`, VLAN 1 management, routed VLAN 50/51 SVIs and four DHCP relay entries |
| Virtual networking | External Hyper-V switch `vSwitch-External` on each standalone host, VLAN 50 on both host uplinks and VLAN 51 on the HOST02 uplink |
| `DC01` | Windows Server 2025 Standard Core, AD DS/DNS/GC/KDC, all five FSMO roles, external reliable NTP and a validated System State backup catalog |
| `HV-HOST02` | Windows Server 2025 Core and Hyper-V; `192.168.1.15`; hosts DC02; OS-visible RAM 7.84 GB; inventory complete; driver hardening remains open |
| `DC02` | Windows Server 2025 Standard Core; additional writable AD DS/DNS/GC/KDC; `192.168.1.16`; domain time hierarchy |
| Directory | Forest/domain `ad.petrovicinfra.com`; NetBIOS name `PETROVIC` |
| `MGMT01` | Domain-joined Windows Server 2025 management server with RSAT, RDP, DHCP and a validated Spooler-only JEA scenario at `192.168.1.13` |
| `LAB-SRV01` | Windows Server 2025 Standard Evaluation Core guest on HV-HOST01. Domain join and Domain-profile WinRM from `MGMT01` validated after firewall hardening |
| `FILE01` | Domain-joined file server and Windows DHCP partner at `192.168.1.12`, with a dedicated 40 GB dynamic data VHDX on NTFS `D:` |
| `VPN01` | Windows Server 2025 Standard Desktop Experience; `192.168.1.14`; RRAS/SSTP + NPS; domain joined in Member Servers OU |
| `CLIENT01` | Windows 11 Enterprise workstation; `192.168.1.20`; Secure Boot and vTPM; joined to the Standard workstation OU; domain logon, Kerberos, GPO, RDP, file mapping, and SSTP VPN client validation completed |
| Identity | Dedicated standard and privileged accounts, structured OUs, Global and Domain Local security groups; `GG-VPN-Users` controls VPN authorization |
| File services | `\\FILE01\IT`; AGDLP-controlled SMB/NTFS access with RO validation; ABE; FSRM hard-quota exhaustion and screening; VSS restore; Domain V2 DFS Namespace; GPP `I:` → `\\ad.petrovicinfra.com\Shares\IT` |
| Remote access | SSTP on `VPN01`; NPS/RADIUS policy grants `vladimir.petrovic` and denies non-members; routed SMB validation through the VPN completed |
| Policy | Domain password/lockout policy, server/user baselines, and `GPO-DriveMap-IT` tested successfully |
| DHCP failover | MGMT01 and FILE01 on HV-HOST01, 50/50 load balance, two relayed VLAN scopes with one reservation each |
| `REPLICA-TEST01` | Restored to Running/Primary on HV-HOST01, Off/Replica on HV-HOST02, normal certificate-based replication |

Detailed implementation and validation notes are in:

- [Lab 01: Core Infrastructure Foundation](labs/01-active-directory/README.md)
- [Lab 02: Network Services — VPN, DHCP, IP ACL and DNS](labs/02-dns/README.md)
- [LAB-NET-01: SW01 Baseline and 802.1Q Hyper-V Integration](labs/02-dns/LAB-NET-01.md)
- [Lab 03: Group Policy](labs/03-group-policy/README.md)
- [Lab 04: FILE01 File Services](labs/04-file-services/README.md)
- [Lab 05: CLIENT01 Domain Integration and Hyper-V Replica](labs/05-hyper-v/README.md)

## Architecture — Current Two-Host Network

SW01 links both standalone Hyper-V hosts. Port `1/0/1` serves HV-HOST02 and `1/0/2` serves HV-HOST01. VLAN 1 carries infrastructure and management traffic. The Alpine guests use VLAN 50 on HV-HOST01 and VLAN 51 on HV-HOST02. SW01 routes between their subnets and relays DHCP to both Windows partners. [Topology diagram, address plan and switch ports](docs/network.md)

```mermaid
flowchart TB
    LAN["Lab LAN gateway"] --- SW["SW01 · VLAN 1 and routed VLAN 50/51"]
    SW --- H1["HV-HOST01 · Hyper-V and WAC"]
    SW --- H2["HV-HOST02 · Hyper-V"]
    H1 --- DC1["DC01 · AD DS, DNS and FSMO"]
    H2 --- DC2["DC02 · AD DS and DNS"]
    DC1 <-->|"AD and DNS replication"| DC2
    H1 --- M["MGMT01 · RSAT and DHCP"]
    H1 --- L["LAB-SRV01 · Server Core"]
    H1 --- F["FILE01 · SMB, DFS and DHCP"]
    H1 --- V["VPN01 · RRAS/SSTP and NPS"]
    H1 --- C["CLIENT01 · Windows 11"]
    M <-->|"DHCP service failover"| F
    C -->|"DFS access"| F
    C -->|"SSTP"| V
    H1 --- RP["REPLICA-TEST01 · Primary"]
    H2 --- RR["REPLICA-TEST01 · Replica"]
    RP -.->|"Hyper-V Replica"| RR
```

The original single-host setup and build evidence remain in the [Lab 01 foundation](labs/01-active-directory/README.md#architecture).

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
- Both DCs reported all five FSMO roles on DC01. DC01 System State backup and catalog validation passed on 29 November. The staging VHDX shares the DC01 physical datastore. NAS transfer and isolated restore are deferred.
- Physical-host outage, FSMO reassignment, AD workload replication and WSFC remain open. HOST02 driver hardening and the cause of the unreported second memory module also remain open.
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

The networking series has completed **3 of 7 numbered labs (43%)**. [Networking status table](docs/network.md#network-project-status)

| Area | Status | Next evidence |
|---|---|---|
| Core AD domain and CLIENT01 integration | Completed and validated | Project 02 tracks resilience and recovery |
| Group Policy — Lab 03 | CLIENT01 tests and cleanup validated. LAB-SRV01 firewall policy validated and retained | Recheck scope if the policy, local rules or management address change |
| AD resilience and recovery — Project 02 | DC02, DNS, replication, guest outage sign-in, time, FSMO ownership and DC01 System State backup catalog validated | NAS copy and isolated restore deferred. Site scenarios open |
| Network services and VPN — Project 03 | LAB-NET-01/02/03, scoped DHCP service resilience, local SSTP/NPS and eight Advanced DNS checks validated | External SSTP behind CGNAT, RRAS boot and accounting, DHCP under an active ACL, and remaining DNS validation |
| Hybrid management — Project 04 | WAC, RSAT, MGMT01 Spooler-only JEA and LAB-SRV01 Kerberos remoting validated | JEA cleanup evidence, WAC second-hop remediation and Azure Arc |
| Hyper-V operations — Project 05 | LAB-SRV01 guest deployment and planned and unplanned Replica recovery validated | LAB-SRV01 ISO removal confirmation, export/import, repeatable inventory, independent restore and physical-host outage |
| File services and TrueNAS — Project 06 | FILE01 access, quota, ABE, VSS, DFS Namespace, drive mapping and cleanup validated | TrueNAS deferred. Independent backup and file services HA remain open |
| Windows and AD hardening — Project 07 | CLIENT01 workstation administration and Windows LAPS recovery credential acceptance validated. LAB-SRV01 Domain WinRM restriction validated | Final GPO version numbers and an independent VPN01 rule check remain unverified. Review remaining LAPS rotation and delegation evidence, Defender, auditing and HOST02 driver work |
| Hybrid identity — Project 08 | Planned | Directory integration |
| [Monitoring — Project 09](labs/09-security-monitoring/README.md) | PerfMon baseline, event correlation, PID attribution and recovery validated | MGMT01 memory and time-source review. Zabbix deferred |
| Failover clustering — Project 10 | Deferred | Read-only readiness before cluster validation |
| Backup and recovery — Project 11 | Planned | Measured independent file, directory and service restores |
| Final incident — Project 12 | Planned | Cross-service troubleshooting and recovery evidence |

## Documentation Standards

- Every lab includes prerequisites, architecture, exact commands, validation, troubleshooting, lessons learned, and limitations.
- Results are marked complete only when they have been tested.
- Check the current lab register, this repository and prior evidence before each sublab. Record failed commands and reconcile configuration, validation, cleanup and publication before moving on. Repeat a passing test only for a documented technical reason.
- Passwords, tokens, private keys, certificates, public home IP addresses, VM disks, ISO images, and raw sensitive exports are never committed.
- Screenshots are optional supporting evidence; commands and observed outcomes provide the primary technical record.
- This is a homelab. Multiple VMs on one physical host do not demonstrate host-level high availability.

## Next Step

Azure Hybrid Management begins with Azure Arc. External SSTP remains open pending a viable inbound path. NAS transfer, isolated AD restore and WSFC readiness remain deferred.

