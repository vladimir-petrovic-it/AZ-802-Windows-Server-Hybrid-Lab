# Lab 02 — Network Services: RRAS VPN and NPS

**Date performed:** 13–14 October 2026

**Status:** Completed and validated

[Advanced DNS implementation and evidence](#december-2026-addendum--advanced-dns)

**Related areas:** Windows Server networking, RRAS, SSTP VPN, Network Policy Server (NPS), RADIUS, Active Directory authorization, certificates, routing, and troubleshooting

## Objective

Deploy and validate a domain-integrated Windows Server remote-access VPN that uses RRAS for the SSTP tunnel, NPS for policy-based authorization, and Active Directory security groups for access control.

The lab also demonstrates an end-to-end routed SMB test through the VPN tunnel, including positive and negative NPS authorization evidence and cleanup of temporary routing and test data.

## Business Scenario

A domain user needs secure remote access to internal Windows Server resources without exposing SMB, RDP, or management ports directly to the Internet. The VPN gateway must authenticate against the existing Active Directory environment and restrict access to an explicitly authorized security group.

This homelab deployment keeps RRAS and NPS on the same Windows Server VM to reduce resource usage while still demonstrating the logical separation between:

- the VPN endpoint and tunnel service;
- the RADIUS/NPS policy engine;
- Active Directory identity and group membership;
- the internal resource being accessed.

No public home IP address, RADIUS shared secret, password, or private key is stored in this repository.

## Scope

This completed block covers:

- deployment of the `VPN01` Generation 2 virtual machine on `HV-HOST01`;
- Windows Server 2025 Standard Evaluation with Desktop Experience;
- domain join and placement in the existing Member Servers OU;
- a static server address outside the router DHCP pool;
- internal AD DNS through `DC01`;
- installation of Remote Access, VPN/RAS, Routing, and NPAS/NPS roles;
- RRAS configured for VPN access;
- NPS registration in Active Directory;
- a dedicated `GG-VPN-Users` authorization group;
- RRAS/NPS policy configuration for MS-CHAPv2 user authentication;
- a dedicated RRAS static client-address pool outside the router DHCP range;
- an SSTP server certificate bound to RRAS;
- certificate trust established on `CLIENT01`;
- an all-users Windows SSTP profile on `CLIENT01`;
- positive VPN authorization for `PETROVIC\vladimir.petrovic`;
- negative VPN authorization for `PETROVIC\adm-vpetrovic`;
- NPS Security events 6272 (grant) and 6273 (deny);
- server-side RRAS connection statistics;
- a temporary host route forcing `FILE01` SMB traffic through the SSTP interface;
- SMB TCP/445 validation with the VPN address as the source;
- read/write/delete validation through the existing DFS path;
- cleanup of the temporary host route, test file, and active VPN session.

Internet-facing router port forwarding, public DNS publication, production PKI, Always On VPN, MFA, IKEv2, DHCP Server deployment, and external-client validation are outside this completed block.

## Environment

| Component | Configuration |
|---|---|
| Hyper-V host | `HV-HOST01` |
| Virtual switch | `vSwitch-External` |
| VPN server | `VPN01`, Windows Server 2025 Standard Evaluation, Desktop Experience |
| VM generation | Generation 2 |
| VM CPU | 2 vCPU |
| VM memory | Dynamic: 1 GB minimum, 2 GB startup, 3 GB maximum |
| OS disk | 60 GB dynamically expanding VHDX |
| Automatic checkpoints | Disabled |
| Domain | `ad.petrovicinfra.com` (`PETROVIC`) |
| Computer OU | `OU=Member Servers,OU=Servers,OU=PetrovicInfra,DC=ad,DC=petrovicinfra,DC=com` |
| AD/DNS server | `DC01` |
| File server | `FILE01` |
| Validation client | `CLIENT01`, Windows 11 Enterprise |
| VPN protocol | SSTP |
| User authentication | MS-CHAPv2 |
| Authorization group | `GG-VPN-Users` |
| NPS policy | `VPN01 VPN Connections` |
| RRAS client-address assignment | Dedicated static pool outside the router DHCP range |
| Client VPN profile | `PetrovicInfra SSTP` |
| VPN server name | `vpn01.ad.petrovicinfra.com` |
| Internal validation resource | `\\ad.petrovicinfra.com\Shares\IT` / SMB TCP 445 |

## Architecture

```mermaid
flowchart LR
    CLIENT["CLIENT01<br/>Windows 11 Enterprise"]
    SSTP["SSTP tunnel<br/>TCP 443"]
    RRAS["VPN01<br/>RRAS"]
    NPS["VPN01<br/>NPS / RADIUS policy"]
    AD["DC01<br/>AD DS + DNS"]
    GROUP["GG-VPN-Users"]
    FILE["FILE01<br/>SMB / DFS"]

    CLIENT --> SSTP --> RRAS
    RRAS --> NPS
    NPS --> AD
    AD --> GROUP
    GROUP --> NPS
    RRAS --> FILE
```

The roles are logically distinct even though RRAS and NPS run on the same VM:

```text
VPN client
    -> RRAS: terminates the VPN tunnel
        -> NPS: evaluates authentication and authorization policy
            -> Active Directory: validates identity and group membership
                -> internal Windows Server resources
```

## Success Criteria

- `VPN01` is a domain member in the existing Member Servers OU.
- `VPN01` uses internal AD DNS and maintains a healthy domain secure channel.
- Remote Access, DirectAccess/VPN (RAS), Routing, and NPAS roles are installed.
- RRAS and NPS services run automatically.
- NPS is registered in Active Directory.
- `GG-VPN-Users` controls VPN authorization.
- The standard user can connect through SSTP.
- The privileged admin account is denied when it is not a member of `GG-VPN-Users`.
- NPS logs a 6272 grant for the allowed user and a 6273 deny for the unauthorized user.
- RRAS assigns a client address from the dedicated VPN pool.
- The SSTP server certificate is trusted by the Windows client.
- TCP 443 from `CLIENT01` to the VPN server succeeds.
- A temporary `/32` route can force FILE01 traffic through the SSTP interface.
- SMB TCP 445 succeeds with the VPN adapter address as the source.
- The standard user can write, read, and delete a test file through the existing DFS path while the FILE01 host route is forced through the VPN.
- The temporary route and test file are removed and the VPN session is disconnected after validation.

## Implementation

### 1. Pre-check the Hyper-V host

Before creating a new VM, host memory, existing VMs, the external switch, default storage paths, available installation media, and free datastore capacity were checked.

The host had approximately 20 GB of installed RAM and sufficient free memory and storage for a small additional Windows Server VM. `VPN01` did not already exist.

The existing storage model was preserved:

```text
V:\Hyper-V\Virtual Machines
V:\Hyper-V\Virtual Hard Disks
V:\ISO
```

No existing VM or disk was recreated.

### 2. Create the VPN01 VM

`VPN01` was created as a Generation 2 VM with:

```text
2 vCPU
Dynamic memory: 1 GB minimum / 2 GB startup / 3 GB maximum
60 GB dynamic OS VHDX
vSwitch-External
Automatic checkpoints disabled
```

Windows Server 2025 Standard Evaluation with Desktop Experience was installed to make the first RRAS/NPS implementation and troubleshooting workflow visible through both MMC consoles and PowerShell.

### 3. Configure networking and join the domain

The VM initially received a DHCP address from the LAN router. Before domain join, AD DNS resolution was validated directly against `DC01`, including the LDAP SRV record for the domain.

The server was then configured with a static address outside the router DHCP scope, the LAN gateway, and `DC01` as the IPv4 DNS server.

Because the router was also advertising itself as an IPv6 DNS server, the IPv6 binding on the `VPN01` Ethernet adapter was disabled for this IPv4-only homelab. This was an intentional lab decision based on an earlier DNS-path issue; it is not a general recommendation to disable IPv6 in production.

`VPN01` was renamed, joined to `ad.petrovicinfra.com`, and placed directly in:

```text
OU=Member Servers,OU=Servers,OU=PetrovicInfra,DC=ad,DC=petrovicinfra,DC=com
```

Validation included:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain

Test-ComputerSecureChannel -Verbose

nltest /dsgetdc:ad.petrovicinfra.com
```

The secure channel returned `True` and DC Locator found `DC01`.

### 4. Install RRAS and NPS roles

The required roles were installed with:

```powershell
Install-WindowsFeature `
    DirectAccess-VPN,Routing,NPAS `
    -IncludeManagementTools
```

Validation confirmed these features as installed:

```text
RemoteAccess
DirectAccess-VPN
Routing
NPAS
```

The first installation attempt failed because PowerShell was not elevated. No feature change occurred during that attempt. The same command succeeded after opening an elevated administrator session.

RRAS was then enabled through a Custom Configuration with **VPN access** selected.

The `RemoteAccess` and `IAS` services were validated as `Running` with `Automatic` startup.

### 5. Create the VPN authorization group

A dedicated AD security group was created in the existing Global groups OU:

```text
GG-VPN-Users
Security / Global
```

`vladimir.petrovic` was added as the allowed VPN user.

The privileged `adm-vpetrovic` account was deliberately left outside this group so it could be used for the negative authorization test.

### 6. Register and configure NPS

NPS was registered in Active Directory. Validation confirmed the `VPN01$` computer account as a member of the built-in:

```text
RAS and IAS Servers
```

A RADIUS client was created for RRAS:

```text
Friendly name: VPN01-RRAS
Device manufacturer: RADIUS Standard
Status: Enabled
```

The RADIUS shared secret is intentionally not documented.

The NPS VPN wizard created the policy path used by this lab. The completed authorization policy was:

```text
Network Policy: VPN01 VPN Connections
Processing order: 1
Access type: Grant Access
Allowed group: PETROVIC\GG-VPN-Users
Authentication method: MS-CHAPv2
```

Because NPS and RRAS are installed on the same server, RRAS displays a notice that authentication and accounting providers are managed through NPS Connection Request Policies. The separate `Authentication provider: RADIUS Authentication` dropdown used by split-server deployments is therefore not used in this topology.

The existing Microsoft Routing and Remote Access Service connection-request policy was retained.

### 7. Configure the RRAS client-address pool

A small static address pool outside the router DHCP range was checked for conflicts and then assigned to RRAS.

The first address in the pool was observed on the server-side RAS interface. Client sessions received subsequent `/32` addresses from the same pool.

This behavior was confirmed with:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

and with `ipconfig` on `CLIENT01`.

### 8. Configure the SSTP certificate

No existing suitable server certificate was present in `Cert:\LocalMachine\My`.

A lab-only self-signed certificate was created for:

```text
vpn01.ad.petrovicinfra.com
```

with:

```text
Type: SSL Server Authentication
RSA: 2048 bit
Hash: SHA-256
EKU: Server Authentication
Private key: present only on VPN01
Validity: two years
```

The certificate was selected under RRAS SSL Certificate Binding and RRAS was restarted.

Only the public `.cer` file was exported for client trust. The private key was not exported.

The public certificate was imported on `CLIENT01` into:

```text
Cert:\LocalMachine\Root
```

The first certificate import attempt failed with `Access is denied` because the PowerShell session was not elevated. The import succeeded after reopening PowerShell as an administrator.

### 9. Validate SSTP reachability

Before creating the client VPN profile, `CLIENT01` validated:

```powershell
Resolve-DnsName 'vpn01.ad.petrovicinfra.com'

Test-NetConnection `
    'vpn01.ad.petrovicinfra.com' `
    -Port 443
```

DNS resolved the VPN server correctly and TCP 443 returned `TcpTestSucceeded = True`.

### 10. Create the Windows VPN client profile

An all-users SSTP profile was created on `CLIENT01`:

```powershell
Add-VpnConnection `
    -Name 'PetrovicInfra SSTP' `
    -ServerAddress 'vpn01.ad.petrovicinfra.com' `
    -TunnelType Sstp `
    -AuthenticationMethod MSChapv2 `
    -EncryptionLevel Required `
    -AllUserConnection `
    -Force
```

The profile initially showed `Disconnected`, with the expected SSTP and MS-CHAPv2 settings.

## Validation

### Positive authorization test

`PETROVIC\vladimir.petrovic` connected successfully through `PetrovicInfra SSTP`.

Client-side evidence included:

```text
ConnectionStatus : Connected
TunnelType       : Sstp
```

and a PPP adapter address from the dedicated RRAS pool.

Server-side evidence from:

```powershell
Get-RemoteAccessConnectionStatistics
```

showed the authenticated domain user, the assigned VPN address, `Sstp`, and the connection start time.

NPS logged Security Event **6272**:

```text
Network Policy Server granted access to a user.
Account Name: PETROVIC\vladimir.petrovic
NAS Identifier: VPN01
```

This proves the connection was not accepted merely because RRAS was listening: the NPS policy authorized the user.

### Negative authorization test

The VPN session was disconnected and the same profile was tested with:

```text
PETROVIC\adm-vpetrovic
```

That account is not a member of `GG-VPN-Users`.

The VPN connection was denied and NPS logged Security Event **6273**.

This validates that the policy is group-based and that a privileged domain account does not receive VPN access simply because it has administrative rights elsewhere.

### Routed SMB test through the VPN tunnel

`CLIENT01` is physically attached to the same lab LAN as `FILE01`, so a normal SMB test would not prove the packet used the VPN.

A temporary host route was therefore created for the `FILE01` address only:

```powershell
New-NetRoute `
    -DestinationPrefix '192.168.1.12/32' `
    -InterfaceIndex $vpn.InterfaceIndex `
    -NextHop '0.0.0.0' `
    -RouteMetric 1 `
    -PolicyStore ActiveStore
```

The `/32` prefix forced only the FILE01 host through the SSTP point-to-point interface.

Validation:

```powershell
Test-NetConnection `
    192.168.1.12 `
    -Port 445 `
    -InformationLevel Detailed
```

returned:

```text
InterfaceAlias    : PetrovicInfra SSTP
SourceAddress     : VPN client address
RemotePort        : 445
TcpTestSucceeded  : True
```

The important evidence is that the source address belonged to the SSTP interface rather than the physical Ethernet adapter.

### SMB read/write/delete test as the standard user

With the FILE01 `/32` route active, a non-elevated PowerShell session was opened as:

```text
PETROVIC\vladimir.petrovic
```

The test used the existing DFS path:

```powershell
$TestFile = '\\ad.petrovicinfra.com\Shares\IT\VPN-Tunnel-Test.txt'

Set-Content $TestFile 'VPN SSTP test'
Get-Content $TestFile
Remove-Item $TestFile
Test-Path $TestFile
```

Results:

```text
VPN SSTP test
False
```

This confirms write, read, delete, and cleanup while FILE01 traffic was explicitly forced through the VPN interface.

An earlier SMB test was performed from an elevated `adm-vpetrovic` shell. It proved transport but not the intended standard-user security context, so it was not used as the final user-access evidence. The test was repeated under `vladimir.petrovic` for the final PASS.

## Cleanup

The temporary FILE01 `/32` route was removed:

```powershell
Remove-NetRoute `
    -DestinationPrefix '192.168.1.12/32' `
    -InterfaceIndex $vpn.InterfaceIndex `
    -Confirm:$false
```

A subsequent route query returned no matching route.

The SMB test file was removed and `Test-Path` returned `False`.

The SSTP session was disconnected:

```powershell
rasdial "PetrovicInfra SSTP" /disconnect
```

`Get-VpnConnection` reported `Disconnected`, and `Get-RemoteAccessConnectionStatistics` returned no active sessions.

The following items remain intentionally because they are the durable result of the lab:

- the `VPN01` VM;
- RRAS and NPS configuration;
- `GG-VPN-Users`;
- NPS policies and AD registration;
- the SSTP server certificate and client trust;
- the `PetrovicInfra SSTP` Windows VPN profile;
- the RRAS static client-address pool.

Temporary exported certificate-file copies were used only as a transport mechanism; deletion of every transport copy was not captured as separate evidence and is not claimed here.

## Troubleshooting and Lessons Learned

### PowerShell elevation matters

Both Windows feature installation and Local Machine certificate-store changes require an elevated token. Domain administrative membership alone does not make a non-elevated PowerShell process unrestricted under UAC.

### RRAS and NPS on the same server behave differently from split-server examples

Many examples show RRAS configured with an explicit `RADIUS Authentication` provider and an external NPS address. With NPS installed locally, the RRAS UI instead directs authentication and accounting configuration to NPS Connection Request Policies.

### NPS grant and deny events must both be queried

A query filtered only for Security Event 6272 continued to show the earlier successful user even after a later denied attempt. Querying both 6272 and 6273 exposed the current positive and negative authorization results.

### Connected does not prove routed application traffic

Because `CLIENT01` and `FILE01` share the physical lab subnet, direct Ethernet access could make SMB appear successful even if the VPN route was not used.

The temporary `/32` route and the observed VPN `SourceAddress` provided the missing proof.

### Security context must be explicit

The first SMB application test was run from an administrative shell. The transport result was valid, but it did not prove standard-user access. The write/read/delete test was therefore repeated in a non-elevated `vladimir.petrovic` session.

### DNS path must be controlled before domain operations

The server initially received the router as its DNS server. AD DNS was validated first and then set explicitly to `DC01`. The router-provided IPv6 DNS path was removed from this IPv4-only lab to avoid repeating the earlier split DNS behavior.

## Security Notes

- No RDP, SMB, WinRM, or WAC management port was exposed directly to the Internet.
- The RADIUS shared secret is not stored in the repository.
- Passwords are not stored in scripts or documentation.
- The SSTP private key remains on `VPN01`.
- The self-signed certificate is a homelab trust model, not a production PKI recommendation.
- MS-CHAPv2 is used here to demonstrate the RRAS/NPS policy chain; stronger certificate/EAP/MFA designs remain future hardening work.
- Public router/NAT validation after relocation remains a separate task.

## Limitations and Next Steps

This completed block validates Windows Server RRAS, SSTP, NPS/RADIUS policy, Active Directory group authorization, certificate trust, and routed access to an internal SMB service.

It does **not** demonstrate:

- an external Internet client traversing the home router;
- production CA-issued certificates;
- Always On VPN;
- IKEv2;
- MFA;
- redundant VPN gateways;
- NPS high availability;
- DHCP Server deployment or DHCP HA;
- physical host high availability.

The later milestones cover DC02 on HV-HOST02, DHCP service resilience and switch ACL testing. The current networking step is a read-only DNS inventory. [AD resilience](../01-active-directory/README.md#november-2026-addendum--second-dc-ad-resilience-and-windows-time) · [Network status](../../docs/network.md#network-project-status)

---

## December 2026 Addendum — DHCPv4 Relay and Failover

**Status:** DHCP service failover, recovery, and manual unicast renewal passed for both reserved clients. Temporary guest access and addressing changes were cleaned up. A saved SW01 export confirmed both test VLANs, SVIs, relay entries and host-port tags.

### Environment and configuration

| Component | Configuration |
| --- | --- |
| DHCP partners | `MGMT01` and `FILE01`, both on `HV-HOST01` |
| Failover relationship | `MGMT01-FILE01-Failover`, 50/50 Load Balance, confirmed `Normal` on both partners. One-hour MCLT, authenticated relationship, automatic state transition disabled |
| Client scopes | `LAB-VLAN50` and `LAB-VLAN51`, one Alpine reservation at the `.100` address in each subnet. Pools run from `.100` to `.200` with an eight-hour normal lease. |
| Routed lab baseline | LAB-NET-02 validated bidirectional ICMP, traceroute via SW01, and gateway ARP. Both directions returned five of five replies with TTL 63. |
| Relay | `SW01` forwards each test VLAN to both DHCP partners, for four relay entries |
| Server return routing | Both DHCP servers have persistent routes to the two client subnets via SW01 |
| Inbound DHCP rules | Relay UDP 67 → 67 from the relay addresses. Direct renewal UDP 68 → 67 is permitted on the Domain profile from the two client subnets, with a separate explicit block covering other IPv4 source ranges |

### Validation

- Both partners showed synchronized scopes and leases in `ActiveReservation` state for the two test clients.
- During the controlled MGMT01 DHCP **service** outage, FILE01 completed Discover, Offer, Request, and ACK for both reserved clients. Each test lease was 3,600 seconds. After MGMT01 recovered, the relationship returned to `Normal`.
- The server return routes were verified. During troubleshooting, each Alpine guest needed a temporary host route to FILE01 through its own VLAN gateway. The first attempt on the VLAN 51 guest used the VLAN 50 gateway and returned `Network unreachable`. Reachability was confirmed after correcting the next hop.
- The initial explicit block for direct DHCP covered the test subnets. The revised block excludes those two subnets. The narrower Domain-profile allow rule carried the direct renewal traffic observed in both captures.
- Both partners issued normal leases of 28,800 seconds after recovery. The DHCP data included the gateway for each VLAN, two DNS servers, and the internal DNS suffix. DNS resolution was outside the validation.

### Direct unicast renewal

The existing SSH sessions used the static guest addresses. Each guest had its reserved secondary address but no active DHCP client, so one BusyBox `udhcpc` process per guest obtained a lease. The PID file matched the running process before `SIGUSR1`. Server-side Windows Packet Monitor captures showed direct UDP 68 → 67 DHCPREQUEST and UDP 67 → 68 DHCPACK, with matching DHCP transaction IDs and DHCP option 53 values 3 and 5.

| Client | Observed source and peer | DHCP transaction ID |
| --- | --- | --- |
| TEST-VM01, VLAN 50 | Reserved `.100` address → FILE01 | `0x94cb8330` |
| TEST-VM02, VLAN 51 | Reserved `.100` address → MGMT01 | `0x6e7a171b` |

### Cleanup and remaining checks

The test clients, secondary lease addresses, temporary host routes, and one-off root/password SSH listeners were removed. Both Hyper-V guest consoles remained available. Traffic between the static guest addresses passed again in both directions with two replies out of two and TTL 63. The lab-only ICMP rule on MGMT01 was disabled. FILE01 already used `Central Europe Standard Time`. Both packet capture sessions were stopped and their evidence retained.

The SW01 running configuration showed all four relay entries. The subsequent startup export confirmed the four entries, VLAN 50/51, both SVI addresses, host-port tags and SSH disabled. Switch startup restore remains untested. Natural T1 timing, DNS resolution, DHCP under an active ACL, a new unreserved client during outage, and physical-host resilience remain unverified.

Protocol and implementation context: [RFC 2131](https://datatracker.ietf.org/doc/html/rfc2131/), [Microsoft DHCP failover documentation](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-failover), and [Windows Packet Monitor](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon).

---

## December 2026 Addendum — LAB-NET-03 IP ACL Validation

**Status:** Completed and validated on 4 December 2026. The test ACL, binding, and temporary TCP listeners were removed after successful rollback. DHCP behavior under the active ACL was not tested.

### Scope and pre-check

The test used the TP-Link JetStream T1600G-18TS V2 switch (`SW01`) at `192.168.1.17`. The ACL configuration and both port and VLAN binding tables were empty before the change. A pre-ACL backup was available. VLAN 50 and 51, their SVIs, and all four DHCP relay entries were present.

The routed baseline passed in both directions between:

- TEST-VM01 on HV-HOST01: `192.168.50.11/24`;
- TEST-VM02 on HV-HOST02: `192.168.51.12/24`.

Both local SVI gateways and the switch management interface remained reachable. An initial proposal omitted the ACL type and incorrectly selected MAC ACL `300`. The operator caught the mismatch, removed ACL `300`, and created the required **IP ACL `500`**, named `LAB-NET-03`.

### ACL policy

| Rule | Action and protocol | Source | Destination | Additional match |
| --- | --- | --- | --- | --- |
| `10` | Deny ICMP | `192.168.50.11/32` | `192.168.51.12/32` | ICMP traffic |
| `15` | Deny TCP | `192.168.50.11/32` | `192.168.51.12/32` | Source port unchecked; destination port `8080`, mask `FFFF`; all TCP flags; logging disabled |
| `20` | Permit Any / No Limit | Any | Any | Final allow rule |

ACL `500` was bound only as **Ingress on VLAN 50**.

### Layer 3 validation

With rules 10 and 20 active, cross-VLAN ICMP failed in both directions with 100% packet loss. This was expected because the ingress rule blocks both the echo request originating in VLAN 50 and an echo reply sent by TEST-VM01 for a request originating in VLAN 51.

The positive controls remained available:

- both guests reached their local SVI gateway with 0% loss;
- SW01 management remained reachable through VLAN 1.

Removing the VLAN binding restored cross-VLAN ICMP.

### Layer 4 validation

TEST-VM02 used BusyBox 1.37.0 `/usr/bin/nc`; the `httpd` applet was unavailable. Two temporary listeners were started from the VM console as `root`:

```sh
nc -lk -p 8080 -s 192.168.51.12 -e /bin/cat &
nc -lk -p 8081 -s 192.168.51.12 -e /bin/cat &
```

Repeated start attempts returned `Address in use`, while `netstat -lntp` confirmed the original listeners as PID `1856` on TCP 8080 and PID `1858` on TCP 8081. From TEST-VM01, both baseline probes were open:

```sh
nc -zv -w 3 192.168.51.12 8080
nc -zv -w 3 192.168.51.12 8081
```

After rule 15 was added and ACL `500` was rebound to VLAN 50 ingress, TCP 8080 timed out while TCP 8081 remained open. ICMP to TEST-VM02 remained blocked, the VLAN 50 SVI remained reachable with 0% loss, and SW01 management remained available. This validated the rule order, the selective TCP destination-port match, and the final permit rule.

### Rollback and cleanup

The VLAN binding was removed first. Both TCP ports returned to open state, and cross-VLAN ICMP recovered without loss. The temporary listeners were then stopped:

```sh
kill 1856 1858
netstat -lntp
```

The final listener table was empty. IP ACL `500` was deleted. The closing audit confirmed:

- ACL Config empty;
- VLAN Binding total `0`;
- Port Binding total `0`;
- VLAN 50 and 51 and both SVIs retained;
- four DHCP relay entries retained;
- bidirectional cross-VLAN ping restored;
- no temporary TCP listeners.

The test ACL and binding were removed from the running configuration. No global Save was performed during this exercise. DHCP under an active ACL remains **untested**.

## December 2026 Addendum — Advanced DNS

**Date performed:** 8–9 December 2026

**Status:** Completed and validated in the scope below

### Objectives and architecture

Audit the existing Windows Server 2025 DNS service, add reverse lookup for the infrastructure LAN, prove upstream query routing, and exercise DNS policies and DNSSEC with disposable zones. MGMT01 was the RSAT administration and primary test station. DC01 handled the capture and hosted both file-backed test zones. DC02 served as the second AD-integrated DNS target. CLIENT01 provided a separate source address for the policy test.

```mermaid
flowchart TB
    M["MGMT01 and CLIENT01"]
    D1["DC01 · AD DS and DNS"]
    D2["DC02 · AD DS and DNS"]
    A["AD-integrated zone data"]
    M -->|DNS queries| D1
    M -->|Direct validation queries| D2
    D1 <-->|AD replication| D2
    D1 --- A
    D2 --- A
```

### Inventory and permanent reverse DNS

The read-only baseline checked zones and A records, forwarders, zone aging, server scavenging and AD replication. The five starting zones were `ad.example.test`, `_msdcs.ad.example.test` and the built-in reverse zones `0.in-addr.arpa`, `127.in-addr.arpa` and `255.in-addr.arpa`. A-record data agreed across the DCs. Record timestamps could differ while the address data and replication checks agreed. Aging was disabled on the checked forward zone, with seven-day no-refresh and refresh intervals. Server scavenging was disabled with a zero interval.

Representative commands from MGMT01 with DNS administration rights. The domain and management subnet in the command examples use documentation values.

```powershell
foreach ($DC in 'DC01', 'DC02') {
    Get-DnsServerZone -ComputerName $DC
    Get-DnsServerResourceRecord -ComputerName $DC -ZoneName 'ad.example.test' -RRType A
    Get-DnsServerForwarder -ComputerName $DC
    Get-DnsServerZoneAging -ComputerName $DC -Name 'ad.example.test'
    Get-DnsServerScavenging -ComputerName $DC
}
repadmin /replsummary
```

The infrastructure subnet lacked a reverse zone. DC01 created `100.51.198.in-addr.arpa` as an AD-integrated primary zone with Domain replication scope and secure dynamic updates. Eight infrastructure PTRs were added explicitly as static records. The following commands show the zone creation and one recorded PTR:

```powershell
Add-DnsServerPrimaryZone -ComputerName DC01 -NetworkId '198.51.100.0/24' `
    -ReplicationScope Domain -DynamicUpdate Secure
Add-DnsServerResourceRecordPtr -ComputerName DC01 -ZoneName '100.51.198.in-addr.arpa' `
    -Name '12' -PtrDomainName 'FILE01.ad.example.test.'
```

| Reverse owner | Target hostname under the example domain |
|---|---|
| `10` | HV-HOST01 |
| `11` | DC01 |
| `12` | FILE01 |
| `13` | MGMT01 |
| `14` | VPN01 |
| `15` | HV-HOST02 |
| `16` | DC02 |
| `20` | CLIENT01 |

The first direct FILE01 PTR query returned an answer from DC01 and NXDOMAIN from DC02. A later check found the same static PTR on both servers. The full validation queried each owner directly against both DNS servers and returned **16 of 16 expected PTR answers**. The zone and records remain in service.

### Default and conditional forwarding

External name resolution succeeded. To identify the upstream actually used, Packet Monitor captured DNS traffic on DC01 while MGMT01 made direct queries. Randomized labels reduced the chance of measuring a cached answer. A previously unseen name can return NXDOMAIN and still provide valid evidence of upstream routing. The successful resolution check and the wire-level path check measured different outcomes.

```powershell
# Run on DC01 in an elevated administrative session.
pktmon filter add AZ802-DNS -p 53
pktmon start --capture --comp nics --pkt-size 0
# Send the test queries from MGMT01 while capture is running.
pktmon stop
```

The default IPv4 path observed on the wire was MGMT01 → DC01 → the existing router forwarder on port 53. Both DNS servers retained the existing IPv4 and link-local IPv6 forwarder entries, the three-second timeout, and the root-hint fallback setting.

```powershell
# Run from MGMT01 against DC01.
Add-DnsServerConditionalForwarderZone -ComputerName DC01 -Name 'example.net' `
    -MasterServers 1.1.1.1 -ReplicationScope Domain
```

Both DCs loaded the AD-integrated, Domain-scope conditional forwarder. Direct UDP and TCP queries for `example.net` returned A answers from each server. The DC01 capture then distinguished these paths:

```mermaid
flowchart TB
    M["MGMT01 query"] --> D["DC01"]
    D -->|Default · example.com| R["Existing router forwarder · port 53"]
    D -->|Conditional · example.net| C["1.1.1.1 · port 53"]
```

| Observed traffic | Capture evidence summary |
|---|---|
| Client leg | MGMT01 sent a DNS query to DC01 |
| Default upstream | DC01 sent a DNS query to the router on port `53` |
| Conditional upstream | DC01 sent a DNS query to `1.1.1.1:53` |

After the test forwarder was removed from DC01, DC02 still displayed `example.net`. A directory query found the forwarder object absent from AD. From MGMT01, `dnscmd DC02 /zoneupdatefromds example.net` refreshed the DNS service view. A subsequent zone inventory confirmed removal on both DCs. Packet Monitor was stopped and its filter list was cleared. The packet-level comparison was performed on DC01.

### DNS Query Resolution Policies

DC01 initially rejected the file-backed zone `policy-test.example` through both `Add-DnsServerPrimaryZone` and `dnscmd localhost /zoneadd`, with Win32 `ERROR_INVALID_NAME 123 (0x7B)`. The DNS directory existed, and the attempted zone and zone file were absent. Creating the file-backed `policytest.test` zone with its corresponding filename succeeded. The reason the first name was rejected remains undetermined.

In the elevated DC01 session, the default scope was assigned `192.0.2.20` and the Management scope `192.0.2.10` for the same `app` record. `AZ802-MGMT01` contained only the MGMT01 source address as a `/32`. The zone-level policy used `ALLOW` and selected the Management scope on that subnet match.

```powershell
Add-DnsServerZoneScope -ZoneName 'policytest.test' -Name 'Management'
Add-DnsServerClientSubnet -Name 'AZ802-MGMT01' -IPv4Subnet '198.51.100.13/32' -PassThru
Add-DnsServerResourceRecordA -ZoneName 'policytest.test' -Name 'app' -IPv4Address '192.0.2.20'
Add-DnsServerResourceRecordA -ZoneName 'policytest.test' -ZoneScope 'Management' `
    -Name 'app' -IPv4Address '192.0.2.10'
Add-DnsServerQueryResolutionPolicy -Name 'AZ802-ManagementPolicy' -Action ALLOW `
    -ClientSubnet 'EQ,AZ802-MGMT01' -ZoneScope 'Management,1' -ZoneName 'policytest.test'
```

```mermaid
flowchart TB
    M["MGMT01"] --> D["DC01 · app.policytest.test"]
    C["CLIENT01"] --> D
    D -->|Source matches policy| P["Management scope · 192.0.2.10"]
    D -->|Default scope| A["192.0.2.20"]
```

Identical direct A queries for `app.policytest.test.` against DC01 returned **192.0.2.10** from MGMT01 and **192.0.2.20** from CLIENT01. The policy, client subnet, custom scope, zone and residual test files were removed and checked.

### DNSSEC signing and unsigning

A read-only inventory on both DCs showed DNSSEC enabled and the existing zones unsigned. On DC01, the isolated file-backed zone `dnssectest.test` started with NS, SOA and `app` A records. Signing with Windows DNS defaults produced RSA-SHA256 keys with rollover enabled and `StoreKeysInAD=False`. The KSK was 2048 bits and the ZSK was 1024 bits. DC01 was the Key Master and the zone used NSEC3 for authenticated denial of existence.

```powershell
Invoke-DnsServerZoneSign -ComputerName DC01 -ZoneName 'dnssectest.test' -SignWithDefault
Get-DnsServerSigningKey -ComputerName DC01 -ZoneName 'dnssectest.test'
Get-DnsServerDnsSecZoneSetting -ComputerName DC01 -ZoneName 'dnssectest.test'
Resolve-DnsName 'dnssectest.test.' -Server DC01 -Type DNSKEY -DnsOnly -DnssecOk
Resolve-DnsName 'app.dnssectest.test.' -Server DC01 -Type A -DnsOnly -DnssecOk
Invoke-DnsServerZoneUnsign -ComputerName DC01 -ZoneName 'dnssectest.test'
```

| Record type | After signing | After unsigning |
|---|---:|---:|
| RRSIG | 8 | 0 |
| DNSKEY | 4 | 0 |
| NSEC3 | 2 | 0 |
| NSEC3PARAM | 1 | 0 |
| NS | 1 | 1 |
| SOA | 1 | 1 |
| A | 1 | 1 |
| **Total** | **18** | **3** |

The DNSKEY query returned key records. A DNSSEC-aware query for the A record returned `192.0.2.10` and an RRSIG covering A. After unsigning, DNS resolution still returned the A record. Signing key objects were still visible in the signing-key inventory at that point.

```mermaid
flowchart TB
    A["Unsigned test zone · 3 records"] -->|Sign with defaults| B["Signed zone · 18 records"]
    B -->|DNSSEC-aware queries| C["DNSKEY and RRSIG observed"]
    C -->|Unsign| D["A still resolves · 3 records"]
    D -->|Remove test zone| E["Zone and zone file absent"]
```

The test zone and its zone file were subsequently removed. The lab used disposable zones and documentation-range A records. Existing AD zones remained unsigned. The observed key lengths describe the Windows defaults used in this lab. Production DNSSEC planning also requires an independent validator, trust-chain and rollover checks, and separate verification of key retirement. This exercise demonstrated signing, response delivery and unsigning. Cryptographic chain validation and final key-store deletion remained open.

### Final validation and lessons learned

| Check | Result |
|---|---|
| AD replication, 9 December at 12:10 local time | DC01 and DC02 each reported **0/5** errors |
| Zone count and retained infrastructure | **7 per DC**. Both AD forward zones, three built-in reverse zones, the new infrastructure reverse zone with eight PTRs, and the system `TrustAnchors` zone |
| `TrustAnchors` | AD-integrated, with Forest scope observed on DC01. Both DCs returned only NS and SOA. No test DNSKEY or DS records remained. The system zone was retained |
| DNS test objects | `example.net`, `policytest.test` and `dnssectest.test` removed. Default forwarders unchanged and existing AD zones unsigned |
| Packet Monitor | No active capture and no configured filters |

Comparing direct DNS answers from both DCs helped identify when a newly replicated record became available. Comparing AD object state with the DNS service view isolated stale conditional-forwarder state. The packet capture demonstrated which forwarder received the upstream query. DNSKEY and RRSIG responses established record delivery for the signed zone.

The remaining validation includes packet-level forwarding on DC02, root-hints fallback, independent DNSSEC cryptographic and chain-of-trust verification, and final signing-key removal from the cryptographic store. Raw packet captures, resolver transaction payloads, key material, privileged account names and public home IP information are excluded from this addendum.

## 9 December Follow-up — VPN Edge and Local Recovery

The earlier local SSTP/NPS authorization and routed SMB tests passed in October. On 9 December, a manual RRAS start restored LAN TCP 443 and TLS, and the expected certificate identity was observed. The follow-up did not include a new SSTP authentication test. Automatic RRAS startup at boot and a fresh NPS accounting write remain open.

The router WAN address and public egress address differed, with the WAN address in shared address space consistent with CGNAT. The external check did not establish the VPN server's TLS identity or an SSTP session. The operator confirmed disabling the temporary forwarding rule. External SSTP remains open pending an inbound ISP path.
