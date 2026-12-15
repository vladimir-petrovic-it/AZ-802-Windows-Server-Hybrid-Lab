# Lab 05 — CLIENT01 Windows 11 Enterprise Domain Integration

**Date completed:** 10 October 2026

**Status:** Completed and validated

**Related AZ-802 areas:** Hyper-V virtual machines, Active Directory Domain Services, DNS, Kerberos, Group Policy, Group Policy Preferences, and role-based file access

## Objective

Deploy a Windows 11 Enterprise workstation on the existing Hyper-V platform and prove that it operates as a fully integrated enterprise client in the `ad.petrovicinfra.com` domain.

## Business Scenario

The environment needs a standard user workstation that receives identity, policy, and file-service configuration from the existing Windows Server infrastructure. The client must use the internal domain controller for DNS and Kerberos, reside in the standard workstation OU, enforce the established user restrictions, and provide the IT file share through the existing AGDLP authorization model.

## Scope

This lab covers:

- deployment of the `CLIENT01` Windows 11 Enterprise virtual machine on `HV-HOST01`;
- Generation 2 security features, including Secure Boot and virtual TPM;
- DNS configuration pointing to `DC01`;
- domain join to `ad.petrovicinfra.com` (`PETROVIC`);
- placement in `OU=Standard,OU=Workstations,OU=PetrovicInfra,DC=ad,DC=petrovicinfra,DC=com`;
- interactive sign-in as `PETROVIC\vladimir.petrovic` and RDP validation;
- Kerberos authentication through `DC01.ad.petrovicinfra.com`;
- application of `GPO-User-Baseline` and `GPO-DriveMap-IT`;
- validation of the `I:` drive mapping to `\\FILE01\IT`;
- validation of the existing `GG-IT-Users` to `DL-FILE01-IT-RW` AGDLP path;
- validation that Command Prompt, Run, and Control Panel restrictions are enforced.

The original deployment scope covers domain integration. Subsequent workstation administration and LAPS evidence is recorded in the [follow-up](#client01-workstation-administration-and-laps-recovery).

## Existing Environment

| Component | Role in this lab |
|---|---|
| `HV-HOST01` | Windows Server 2025 Datacenter Core Hyper-V host for `CLIENT01` |
| `DC01` | AD DS, DNS, Kerberos KDC, and Group Policy for `ad.petrovicinfra.com` |
| `MGMT01` | Existing domain management workstation with RSAT and GPMC |
| `FILE01` | Hosts the `\\FILE01\IT` SMB share |
| `CLIENT01` | Windows 11 Enterprise domain workstation |
| Domain | `ad.petrovicinfra.com` |
| NetBIOS name | `PETROVIC` |
| Workstation OU | `OU=Standard,OU=Workstations,OU=PetrovicInfra,...` |
| Test identity | `PETROVIC\vladimir.petrovic` |

The client IP address and detailed virtual hardware allocation were not captured as final evidence, so they are deliberately not asserted here.

## Architecture

```mermaid
flowchart LR
    HOST["HV-HOST01<br/>Hyper-V host"]
    CLIENT["CLIENT01<br/>Windows 11 Enterprise<br/>Secure Boot + vTPM"]
    DC["DC01<br/>AD DS + DNS + Kerberos<br/>ad.petrovicinfra.com"]
    GPO1["GPO-User-Baseline"]
    GPO2["GPO-DriveMap-IT"]
    GG["GG-IT-Users"]
    DL["DL-FILE01-IT-RW"]
    FILE["FILE01<br/>\\\\FILE01\\IT"]
    DRIVE["I: drive"]

    HOST --> CLIENT
    CLIENT -->|"DNS, domain join, logon, Kerberos"| DC
    DC --> GPO1 --> CLIENT
    DC --> GPO2 --> CLIENT
    CLIENT -->|"vladimir.petrovic"| GG --> DL --> FILE
    GPO2 --> DRIVE --> FILE
```

## Implementation Summary

### 1. Deploy the workstation VM

`CLIENT01` was deployed on `HV-HOST01` as a Windows 11 Enterprise virtual machine. Secure Boot and a virtual TPM were enabled to provide the expected Windows 11 Generation 2 security baseline.

### 2. Configure domain DNS and join Active Directory

The client was configured to use `DC01` as its DNS server, then joined to:

```text
ad.petrovicinfra.com
```

The computer account was placed in the existing standard workstation path:

```text
OU=Standard,OU=Workstations,OU=PetrovicInfra,DC=ad,DC=petrovicinfra,DC=com
```

No new OU, group, share, or GPO was created for this lab.

### 3. Validate domain sign-in and Kerberos

The standard domain account `PETROVIC\vladimir.petrovic` signed in successfully. RDP access to the client was confirmed. Kerberos ticket inspection showed a valid ticket-granting ticket and identified `DC01.ad.petrovicinfra.com` as the Key Distribution Center.

### 4. Validate Group Policy processing

The existing user-side policies were processed on `CLIENT01`:

- `GPO-User-Baseline` enforced the expected user restrictions;
- `GPO-DriveMap-IT` delivered the departmental file-share mapping.

The restrictions were tested directly: Command Prompt, Run, and Control Panel were unavailable to the standard user as designed.

### 5. Validate file-service integration

`GPO-DriveMap-IT` mapped:

```text
I: -> \\FILE01\IT
```

The mapped drive was accessible. Authorization continued to use the existing AGDLP chain:

```text
vladimir.petrovic
    -> GG-IT-Users
        -> DL-FILE01-IT-RW
            -> SMB Change + NTFS Modify on \\FILE01\IT
```

The user also retained `DL-MGMT01-RDP` in the security token, consistent with the previously implemented RDP authorization model.

## Validation Evidence

| Test | Observed result | Status |
|---|---|---|
| Windows edition | `CLIENT01` runs Windows 11 Enterprise | PASS |
| VM security | Secure Boot and virtual TPM are enabled | PASS |
| Domain join | Client joined `ad.petrovicinfra.com` | PASS |
| OU placement | Computer object is in the Standard workstation OU | PASS |
| Domain sign-in | `PETROVIC\vladimir.petrovic` signed in successfully | PASS |
| Remote access | RDP connection to `CLIENT01` succeeded | PASS |
| Kerberos | Valid TGT present; KDC is `DC01.ad.petrovicinfra.com` | PASS |
| User baseline | `GPO-User-Baseline` applied | PASS |
| Drive mapping | `GPO-DriveMap-IT` applied and created `I:` | PASS |
| File access | `I:` opened `\\FILE01\IT` successfully | PASS |
| Authorization | `GG-IT-Users` to `DL-FILE01-IT-RW` membership path present | PASS |
| User restrictions | Command Prompt, Run, and Control Panel were blocked | PASS |

## Security and Design Notes

- The workstation uses internal AD DNS rather than a public resolver for domain operations.
- Authentication was verified as Kerberos-based through the domain controller.
- File access is granted through group nesting; no new direct user ACL was introduced.
- The client reuses the established OU, GPO, and FILE01 authorization design instead of duplicating resources.
- This lab validates a client running on the same physical Hyper-V host as the server VMs; it does not demonstrate host-level availability.
- Passwords, ticket contents, VM disks, ISO images, and other sensitive or large artifacts are not stored in the repository.

## Completion and Follow-up

The deployment and integration objectives are complete. `CLIENT01` is a working Windows 11 Enterprise domain workstation with validated DNS, domain authentication, Kerberos, Group Policy, file mapping, and user restrictions.

The Windows installation ISO was removed from the virtual DVD drive and a clean-state checkpoint named `DomainJoined-Baseline` was created after validation.

A Hyper-V checkpoint provides a short-term lab rollback point. The drive mapping later moved to the validated domain DFS path. Fresh sign-in through DC02 during a DC01 guest outage also passed. [DFS validation](../04-file-services/README.md) · [DC02 sign-in evidence](../01-active-directory/README.md#17-november-follow-up--dc02-tgt-and-recovery-evidence)

## Hyper-V Replica — Planned Failover and Failback

**Validation date:** 29 November 2026  
**Status:** PASS for the planned disaster recovery exercise.

A disposable virtual machine moved to its replica host during a planned failover. Reverse replication resumed, and a subsequent planned failback returned the virtual machine to its original host. The original replication direction resumed, and both hosts reported normal replication health.

Two disposable guest files passed SHA-256 integrity checks after failback. The test files were removed and their absence was verified on the primary guest. Replication of the deletions was not independently verified.

The exercise validated planned recovery for a single virtual machine. The subsequent unplanned recovery exercise is documented below. Clustered high availability and physical-host outage remain open.

## Hyper-V Replica — Unplanned Failover and Planned Failback

**Validation date:** 1 December 2026

**Status:** PASS for controlled recovery of `REPLICA-TEST01` and restoration of its original replication direction.

The exercise simulated an outage of the disposable Alpine VM. Both physical hosts and both domain controllers remained running. The operator recovered the guest on `HV-HOST02`, completed failover, reversed replication to `HV-HOST01`, and performed a planned failback. Hyper-V event evidence included IDs `32308`, `32310`, `19080`, and `32305`.

### Recovery measurements and data integrity

| Check | Observed result |
|---|---|
| Recovery time | **6 min 12.57 s** from the simulated outage to the first confirmed guest network reachability, including manual operator response. |
| Recovery point age | **3 min 24.66 s** at the simulated outage. The exercise deliberately suspended replication before writing marker B, so normal replication RPO remains unmeasured. |
| Data integrity | Marker A had the same SHA-256 before the outage, after recovery, and after failback (`b76178d2ba1e6c05373bb00a897e801eafc2d21e108516f509676422bc1bcd04`). Marker B, written after suspension, was absent on recovery and after failback as expected. |
| Network after failback | The original guest network identity was restored. Four gateway probes succeeded with 0% packet loss. |

### Troubleshooting and final state

- Reverse replication initially hit a VM-level `AllowedPrimaryServer` error. Applying the existing authorization entry for the incoming primary to the VM on the receiving host resolved it.
- A transient `Get-VMReplication` error appeared immediately after the reverse operation. A later status query confirmed successful replication without rerunning the reverse operation.

| Host | VM state | Replication mode | Replication state and health |
|---|---|---|---|
| `HV-HOST01` | Running | Primary | Replicating / Normal |
| `HV-HOST02` | Off | Replica | Replicating / Normal |

The original certificate-based replication direction from `HV-HOST01` to `HV-HOST02` was restored over HTTPS TCP 443. The final snapshot queries returned no snapshots.

The operator explicitly confirmed cleanup of the test data on the restored primary guest. The exact cleanup time was not recorded, and deletion on the replica was not independently verified.

Physical-host loss and clustered high availability remain open. The read-only Windows Server Failover Clustering readiness assessment is deferred.

## December 2026 Addendum — LAB-SRV01 Server Core Deployment

On 15 December, `LAB-SRV01` was deployed on `HV-HOST01` as a Generation 2 guest with two vCPUs, 2 GB minimum and startup memory, 3.5 GB maximum memory and a dynamically expanding 60 GB VHDX. The guest uses the external Hyper-V switch and has automatic checkpoints disabled. Windows Server 2025 Standard Evaluation Server Core reported build 26100.

The guest uses static IPv4 and the two internal AD DNS servers. A router-advertised IPv6 resolver remained visible after clearing the IPv6 DNS setting. Disabling the Ethernet IPv6 binding was confirmed for this IPv4-only lab segment.

The computer object was enabled in the Member Servers OU. The domain secure channel returned True and DC discovery selected DC02. From `MGMT01`, Kerberos WinRM identification and an interactive `Enter-PSSession` succeeded. The remote session returned the expected hostname and Windows PowerShell 5.1.26100.1591. RDP enablement and post-installation ISO removal remain unverified.

## CLIENT01 Workstation Administration and LAPS Recovery

The October lab validated acceptance of the current Windows LAPS credential for the managed local recovery account. A separate console launch authenticated under that identity, but the resulting PowerShell window did not accept input. The operator subsequently confirmed credential acceptance. Full interactive console use, scheduled password rotation, complete policy and delegation readback, and cleanup remain unverified.

The workstation administrator and standard user were tested separately. The dedicated workstation administrator had administrative access through the workstation administrators group, and the standard domain user did not. The follow-up confirmed the intended local group model without routine Domain Admin access.
