# PetrovicInfra Network Architecture

**Current as of 4 December 2026.** SW01 connects the two standalone Hyper-V hosts, routes the two Alpine test VLANs, and relays DHCP to both Windows partners.

## Physical and Virtual Topology

```mermaid
flowchart TD
    GW["LAN gateway · 192.168.1.1"] ---|"LAN · uplink port unrecorded"| SW["SW01 · JetStream · 192.168.1.17"]
    SW ---|"1/0/2 · VLAN 1 LAN + tagged 50"| H1["HV-HOST01 · .10 · vSwitch-External"]
    SW ---|"1/0/1 · untagged 1 + tagged 50 and 51"| H2["HV-HOST02 · .15 · vSwitch-External"]
    H1 --- M["MGMT01 · .13 · RSAT and DHCP"]
    H1 --- F["FILE01 · .12 · SMB/DFS and DHCP"]
    H1 --- S["DC01 · VPN01 · CLIENT01"]
    H2 --- D["DC02 · .16"]
    H1 ---|"vNIC access VLAN 50"| V1["TEST-VM01 · 192.168.50.11"]
    H2 ---|"vNIC access VLAN 51"| V2["TEST-VM02 · 192.168.51.12"]
    SW --- L3["SVIs · VLAN 50 .50.1 and VLAN 51 .51.1"]
    L3 -->|"DHCP relay from both SVIs"| M
    L3 -->|"DHCP relay from both SVIs"| F
    M -.->|"WinRM / Hyper-V Manager"| H1
    M -.->|"WinRM / Hyper-V Manager"| H2
```

VLAN 1 carries host management and infrastructure traffic. MGMT01 resolves host names through the internal AD DNS namespace `ad.petrovicinfra.com`. Each Alpine guest uses a static address and a route to the other test subnet through its local SVI. Both Windows DHCP servers hold return routes to both test subnets through SW01.

## IP Plan

| Network | Address or range | Endpoint or purpose |
| --- | --- | --- |
| VLAN 1 / `192.168.1.0/24` | `192.168.1.1` | LAN gateway and SW01 static default route next hop. |
| VLAN 1 | `192.168.1.10` | HV-HOST01, standalone Hyper-V host. |
| VLAN 1 | `192.168.1.11` | DC01, AD DS/DNS and primary SW01 SNTP source. |
| VLAN 1 | `192.168.1.12` | FILE01, file services and Windows DHCP partner. |
| VLAN 1 | `192.168.1.13` | MGMT01, domain-joined administration server and Windows DHCP partner. |
| VLAN 1 | `192.168.1.14` | VPN01, RRAS/SSTP and NPS. |
| VLAN 1 | `192.168.1.15` | HV-HOST02, standalone Hyper-V host. |
| VLAN 1 | `192.168.1.16` | DC02, AD DS/DNS and secondary SW01 SNTP source. |
| VLAN 1 | `192.168.1.17` | SW01 management. |
| VLAN 1 | `192.168.1.20` | CLIENT01, domain workstation. |
| LAN DHCP | `192.168.1.50–192.168.1.200` | Existing router pool from the infrastructure baseline. |
| VPN pool | `192.168.1.201–192.168.1.210` | RRAS/SSTP client assignments. |
| VLAN 50 / `192.168.50.0/24` | `192.168.50.1`, `192.168.50.11` | SW01 SVI and static TEST-VM01 on HV-HOST01. |
| VLAN 51 / `192.168.51.0/24` | `192.168.51.1`, `192.168.51.12` | SW01 SVI and static TEST-VM02 on HV-HOST02. |

## DHCP Relay and Client Scopes

| Client VLAN | Windows DHCP scope | Pool and reservation | Relay destinations |
| --- | --- | --- | --- |
| 50 | `LAB-VLAN50` | `.100–.200`, TEST-VM01 reserved at `.100` | MGMT01 and FILE01 |
| 51 | `LAB-VLAN51` | `.100–.200`, TEST-VM02 reserved at `.100` | MGMT01 and FILE01 |

The Windows failover relationship uses 50/50 load balancing. Both partners ran on HV-HOST01 during the service-outage trial. After DHCP testing, the Alpine guests returned to their static addresses. The saved SW01 export confirmed both SVIs, host-port tagging, all four relay entries, and SSH disabled. [DHCP evidence](../labs/02-dns/README.md#december-2026-addendum--dhcpv4-relay-and-failover)

## SW01 Port Map

| Port | Endpoint | VLAN 1 | VLAN 50 `LAB-TEST` | VLAN 51 `ISOLATION-TEST` | Port classification |
| --- | --- | --- | --- | --- | --- |
| `1/0/1` | HV-HOST02 | Untagged | Tagged | Tagged | PVID 1, ingress checking enabled, Admit All. |
| `1/0/2` | HV-HOST01 | Member (final egress flag unverified) | Tagged | None | PVID 1, ingress checking enabled, Admit All. |
| `1/0/3–18` | Physical assignments unrecorded | Members | None | None | Router uplink port and individual PVIDs unrecorded. |

PVID 1 classifies untagged ingress on the host-facing ports. The saved export confirms tagged VLAN 50 on both host ports and tagged VLAN 51 on port `1/0/1`. The final VLAN 1 egress flag on port `1/0/2` remains unverified.

## Network Project Status

| Milestone | Status | Evidence and scope |
| --- | --- | --- |
| [LAB-NET-01](../labs/02-dns/LAB-NET-01.md) | PASS | Switch baseline, both Hyper-V management connections, cross-host VLAN 50 ICMP/ARP, VLAN 51 isolation and recovery. |
| [LAB-NET-02](../labs/02-dns/README.md#december-2026-addendum--dhcpv4-relay-and-failover) | PASS | Bidirectional inter-VLAN routing through local SVIs, traceroute and gateway ARP. Saved switch configuration later verified. |
| [LAB-NET-03](../labs/02-dns/README.md#december-2026-addendum--lab-net-03-ip-acl-validation) | PASS | VLAN 50 ingress IP ACL blocked ICMP and TCP 8080 between the two guests. TCP 8081, local gateways and management stayed available. Rollback restored traffic and removed ACL, bindings and listeners. |
| [Windows DHCP service resilience](../labs/02-dns/README.md#december-2026-addendum--dhcpv4-relay-and-failover) | PASS for both reserved clients | Service outage, recovery and manual unicast renewal. DHCP under an active ACL remains untested. |
| [Advanced DNS](../labs/02-dns/README.md#december-2026-addendum--advanced-dns) | PASS in the tested scope | AD-integrated reverse DNS, 16 PTR answers, DC01 forwarding captures, client-based query policy, DNSSEC sign/unsign and cleanup. |

**Networking roadmap progress: 3 of 7 numbered labs complete (43%, rounded).** The [repository roadmap](../README.md#repository-roadmap) tracks the broader Windows Server and hybrid work.
