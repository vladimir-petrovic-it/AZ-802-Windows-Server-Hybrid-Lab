# PetrovicInfra Network Architecture

**Current as of 29 November 2026.** See [LAB-NET-01](../labs/02-dns/LAB-NET-01.md) for the SW01 baseline, management workflow, build commands and test evidence.

## Physical and Virtual Topology

```mermaid
flowchart TD
    GW["LAN gateway · 192.168.1.1"] ---|"LAN · uplink port unrecorded"| SW["SW01 · JetStream · 192.168.1.17"]
    SW ---|"1/0/2 · VLAN 1 LAN + tagged 50"| H1["HV-HOST01 · .10 · vSwitch-External"]
    SW ---|"1/0/1 · untagged 1 + tagged 50 and 51"| H2["HV-HOST02 · .15 · vSwitch-External"]
    H1 --- M["MGMT01 · .13 · domain joined"]
    H1 --- S["DC01 · FILE01 · VPN01 · CLIENT01"]
    H2 --- D["DC02 · .16"]
    H1 ---|"vNIC access VLAN 50"| V1["TEST-VM01 · 192.168.50.11"]
    H2 ---|"vNIC access VLAN 50"| V2["TEST-VM02 · 192.168.50.12"]
    M -.->|"WinRM / Hyper-V Manager"| H1
    M -.->|"WinRM / Hyper-V Manager"| H2
```

The standalone Hyper-V hosts share the existing LAN with their management interfaces and infrastructure guests. MGMT01 uses the internal AD DNS namespace `ad.petrovicinfra.com` for host name resolution. SW01 forwards the tagged lab VLAN independently of its VLAN 1 management interface and default route. The routed LAN gateway and the VLAN 50 lab subnet serve different purposes. VLAN 50 has no gateway configured for this lab.

## IP Plan

| Network | Address or range | Endpoint or purpose |
| --- | --- | --- |
| VLAN 1 / `192.168.1.0/24` | `192.168.1.1` | LAN gateway and SW01 static default route next hop. |
| VLAN 1 | `192.168.1.10` | HV-HOST01, standalone Hyper-V host. |
| VLAN 1 | `192.168.1.11` | DC01, AD DS/DNS and primary SW01 SNTP source. |
| VLAN 1 | `192.168.1.12` | FILE01, file services. |
| VLAN 1 | `192.168.1.13` | MGMT01, domain-joined administration server. |
| VLAN 1 | `192.168.1.14` | VPN01, RRAS/SSTP and NPS. |
| VLAN 1 | `192.168.1.15` | HV-HOST02, standalone Hyper-V host. |
| VLAN 1 | `192.168.1.16` | DC02, AD DS/DNS and secondary SW01 SNTP source. |
| VLAN 1 | `192.168.1.17` | SW01 management. |
| VLAN 1 | `192.168.1.20` | CLIENT01, domain workstation. |
| LAN DHCP | `192.168.1.50–192.168.1.200` | Existing router pool from the infrastructure baseline. |
| VPN pool | `192.168.1.201–192.168.1.210` | RRAS/SSTP client assignments. |
| VLAN 50 / `192.168.50.0/24` | `192.168.50.11` and `192.168.50.12` | Static Alpine guests on HV-HOST01 and HV-HOST02, respectively. |
| VLAN 51 | No dedicated subnet assigned | Layer 2 isolation test. TEST-VM02 temporarily retained `192.168.50.12/24` and returned to VLAN 50 after the test. |

## SW01 Port Map

| Port | Endpoint | VLAN 1 | VLAN 50 `LAB-TEST` | VLAN 51 `ISOLATION-TEST` | Port classification |
| --- | --- | --- | --- | --- | --- |
| `1/0/1` | HV-HOST02 | Untagged | Tagged | Tagged | PVID 1, ingress checking enabled, Admit All. |
| `1/0/2` | HV-HOST01 | Member (final egress flag unverified) | Tagged | None | PVID 1, ingress checking enabled, Admit All. |
| `1/0/3–18` | Physical assignments unrecorded | Members | None | None | Router uplink port and individual PVIDs unrecorded. |

VLAN 50 has no untagged member ports in this test. PVID 1 classifies untagged ingress on the host-facing ports. VLAN 1 membership is visible for ports `1/0/1–18`. The retained records agree on PVID 1 and disagree on whether port `1/0/2` received a final untagged-egress readback. The available switch membership view corroborates VLAN 50 on ports 1 and 2 and VLAN 51 on port 1 after recovery.

## Network Project Status

| Status | Scope |
| --- | --- |
| Implemented | SW01 management baseline, port protections, SNTP, tagged test network and centralized management of both Hyper-V hosts. |
| Validated | Both host connections from MGMT01, SNTP source and port-counter observations, VLAN 50 ICMP/ARP across the two physical hosts, VLAN 51 isolation, and communication recovery on VLAN 50. |
| Planned | Inter-VLAN routing, then ACL policy and validation. Windows DHCP remains a separate roadmap item. |

**Networking roadmap progress: 1 of 7 labs complete (14%, rounded).** This count applies to the networking lab series. The repository's broader Windows Server and hybrid roadmap is tracked in the [main README](../README.md#repository-roadmap).
