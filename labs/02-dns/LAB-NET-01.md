# LAB-NET-01 — 802.1Q VLAN and Hyper-V Integration

**Status:** Completed and validated on 29 November 2026.  
**Scope:** SW01 commissioning, management of two standalone Hyper-V hosts from MGMT01, and a cross-host Layer 2 VLAN test.

This report preserves the 29 November Layer 2 topology. The current routed topology and VLAN membership are documented in the [network architecture](../../docs/network.md).

## Implemented — SW01 Baseline

| Area | Recorded configuration |
| --- | --- |
| Platform | TP-Link JetStream T1600G-18TS V2.0, firmware `2.0.5 Build 20200304`. |
| Management | VLAN 1 (System-VLAN) at `192.168.1.17/24`. Static IPv4 default route `0.0.0.0/0` via `192.168.1.1` for switch management. |
| Management hardening | HTTPS enabled. Telnet disabled. HTTP disablement, certificate trust, SSH/SNMP settings and a management ACL lack final verification. |
| RSTP | Enabled on host-facing ports `1/0/1` and `1/0/2`, with Edge enabled, priority `128`, path cost Auto (shown as `20000`), and P2P Auto. Ports `1/0/3–10` were recorded with STP and Edge disabled. |
| LLDP | Globally enabled, forwarding disabled, Tx interval `30 s`, hold multiplier `4` (TTL `120 s`). Host-facing ports set to Tx & Rx with notifications disabled. |
| Storm Control | On both host-facing ports, rate mode kbps, broadcast `9984 kbps` read back after entering `10000`, multicast and unknown unicast `0` (no limit configured), action Drop, recovery time `0`. |
| Loopback Detection | Enabled on both host-facing ports, detection interval `30 s`, auto-recovery `90 s`, operation Alert, recovery Auto. |
| SNTP | Primary `192.168.1.11` (DC01), secondary `192.168.1.16` (DC02), hourly polling and UTC+01:00 with Europe DST enabled. The recorded source was `NTP Server`. DC01 offset was approximately `19 ms` during the check. |
| Configuration backup | The operator confirmed a backup was taken. The export filename, destination, saved startup state and restore test have no retained confirmation. |

The port counters below are a point-in-time commissioning snapshot. The inspected alignment, collision, undersize and jumbo error counters were zero. LLDP showed 11 transmitted frames, zero received frames and zero errors/discards on each host-facing port. LLDP neighbor discovery was therefore unverified.

| SW01 port | Endpoint | RX packets | TX packets | RX traffic | TX traffic |
| --- | --- | ---: | ---: | ---: | ---: |
| `1/0/1` | HV-HOST02 | 8,525 | 19,572 | 2.97 MB | 17.77 MB |
| `1/0/2` | HV-HOST01 | 141,721 | 747,414 | 42.19 MB | 763.40 MB |

## Implemented and Validated — Centralized Hyper-V Administration

MGMT01 (`192.168.1.13`) is domain joined. Both Windows Server 2025 Hyper-V hosts remain standalone, with an external `vSwitch-External` on each. The initial GUI connection returned `You do not have the required permission to complete this task`. DNS resolution, WinRM responsiveness and Hyper-V authorization were checked separately before configuring credential delegation.

The initial IP-based TrustedHosts list contained `192.168.1.10,192.168.1.15`. `Test-WSMan` succeeded, and an explicit Negotiate session to HV-HOST01 ran `whoami` and `Get-VM` with a host-local administrative identity. This established the PowerShell management path before the GUI fix. Private DNS resolved the two host FQDNs to their LAN addresses. The final GUI connections used both FQDNs, host-local credentials and scoped CredSSP delegation.

```powershell
# On MGMT01, elevated Windows PowerShell. Keep any existing TrustedHosts entries in use.
$hosts = 'HV-HOST01.ad.petrovicinfra.com', 'HV-HOST02.ad.petrovicinfra.com'
$hosts | ForEach-Object { Resolve-DnsName -Name $_ -Type A }
Get-Item WSMan:\localhost\Client\TrustedHosts
Set-Item WSMan:\localhost\Client\TrustedHosts -Value '192.168.1.10,192.168.1.15' -Concatenate
Test-WSMan -ComputerName 192.168.1.10
Test-WSMan -ComputerName 192.168.1.15
$localCredential = Get-Credential -Message 'Enter the HV-HOST01 local administrative identity'
Enter-PSSession -ComputerName 192.168.1.10 -Authentication Negotiate -Credential $localCredential
# Execute inside the remote session.
whoami
Get-VM
Exit-PSSession
```

The lab used `Enable-WSManCredSSP -Role Server -Force` on each host. On MGMT01, add the two FQDNs to TrustedHosts and delegate to those exact hosts.

```powershell
# On each Hyper-V host, elevated Windows PowerShell.
Enable-WSManCredSSP -Role Server -Force

# On MGMT01, elevated Windows PowerShell.
$hosts = 'HV-HOST01.ad.petrovicinfra.com', 'HV-HOST02.ad.petrovicinfra.com'
Set-Item WSMan:\localhost\Client\TrustedHosts -Value ($hosts -join ',') -Concatenate
Enable-WSManCredSSP -Role Client -DelegateComputer $hosts -Force
```

On MGMT01, enable **Allow delegating fresh credentials with NTLM-only server authentication** under `Computer Configuration → Administrative Templates → System → Credentials Delegation`. Add `wsman/HV-HOST01.ad.petrovicinfra.com` and `wsman/HV-HOST02.ad.petrovicinfra.com`, then apply with `gpupdate /force`. In Hyper-V Manager, use **Connect to Server**, enter the host FQDN, select **Connect as another user**, and provide the host-local identity in `HOSTNAME\<local-admin>` form. Management of both hosts from MGMT01 was confirmed. Credential delegation was scoped to these lab hosts and uses a workgroup trust model.

## Implemented — Alpine Test Guests

| Guest | Physical host | ISO path used in the lab recipe | IPv4 |
| --- | --- | --- | --- |
| TEST-VM01 | HV-HOST01 | `V:\ISO\alpine-virt-3.24.4-x86_64.iso` | `192.168.50.11/24` |
| TEST-VM02 | HV-HOST02 | `C:\ISO\alpine-virt-3.24.4-x86_64.iso` | `192.168.50.12/24` |

Both test VMs used Generation 2, 1 vCPU, 512 MB startup RAM, ISO boot, no VHDX and Secure Boot off for the test guests. Each virtual NIC was assigned access VLAN 50 on its local external vSwitch. The following reconstructs the recipe from the lab notes. Run it on the target host after selecting that host's VM and ISO from the table.

```powershell
$vm = 'TEST-VM01'
$iso = 'V:\ISO\alpine-virt-3.24.4-x86_64.iso'

New-VM -Name $vm -Generation 2 -MemoryStartupBytes 512MB -NoVHD -SwitchName 'vSwitch-External'
Set-VMProcessor -VMName $vm -Count 1
Add-VMDvdDrive -VMName $vm -Path $iso
Set-VMFirmware -VMName $vm -EnableSecureBoot Off -FirstBootDevice (Get-VMDvdDrive -VMName $vm)
Set-VMNetworkAdapterVlan -VMName $vm -Access -VlanId 50
Get-VMNetworkAdapterVlan -VMName $vm
Start-VM -Name $vm
```

Inside the live Alpine guests, configure `eth0` with the respective static address. No DHCP lease, DNS server or default gateway was needed for this experiment. Check the connected `192.168.50.0/24` route and run the peer tests from each guest.

```sh
# TEST-VM01. On TEST-VM02, swap .11 and .12 in the commands below.
ip link set eth0 up
ip addr add 192.168.50.11/24 dev eth0
ip addr show dev eth0
ip route
ping -c 5 192.168.50.12
ip neigh show dev eth0
```

Hyper-V applies the 802.1Q tag on the physical path for these access-mode vNICs. The Alpine guests use a plain `eth0` interface. Both SW01 host ports carry tagged VLAN 50, so same-subnet traffic crosses SW01 at Layer 2.

## Validation Evidence

| Check | Direction or change | Recorded result |
| --- | --- | --- |
| Positive ICMP | TEST-VM01 / HV-HOST01 → TEST-VM02 / HV-HOST02 on VLAN 50 | **PASS** — 5/5 replies, 0% loss, min/avg/max RTT `0.457/1.533/3.673 ms`. |
| Reverse ICMP | TEST-VM02 / HV-HOST02 → TEST-VM01 / HV-HOST01 on VLAN 50 | **PASS** — 5/5 replies, 0% loss, min/avg/max RTT `0.685/0.894/1.233 ms`. |
| ARP | `ip neigh` in the guests | **PASS** — peer entries resolved on `eth0`. `STALE` and `REACHABLE` were recorded. |
| Negative isolation | TEST-VM02 changed to VLAN 51 on HV-HOST02 with both guest IPs held constant | **PASS** — 100% packet loss while the guests were on different VLANs. |
| Recovery | TEST-VM02 returned to access VLAN 50 with its original IP | **PASS** — cross-host communication restored. |

The negative test changed only the vNIC VLAN on HV-HOST02. SW01 retained `ISOLATION-TEST` (VLAN 51) with `1/0/1` as its sole member after TEST-VM02 returned to VLAN 50.

```powershell
# On HV-HOST02, run the ping check between these two commands.
Set-VMNetworkAdapterVlan -VMName 'TEST-VM02' -Access -VlanId 51
# After recording the isolation result, restore and repeat the peer check.
Set-VMNetworkAdapterVlan -VMName 'TEST-VM02' -Access -VlanId 50
Get-VMNetworkAdapterVlan -VMName 'TEST-VM02'
```

## Limits and Next Steps

- This validation covers the two hosts and their guest-to-guest Layer 2 path. RSTP convergence, a deliberately induced loop, storm-threshold enforcement and SNTP failover were outside the test scope.
- Inter-VLAN routing, saved startup configuration and ACL behavior were validated in later labs. Switch restore and wider management-plane hardening checks remain open. [Current network status](../../docs/network.md#network-project-status)
- The results were transcribed from the 29 November lab record and operator confirmation. Original screenshots were unavailable for attachment. This repository excludes credentials and the raw switch backup.

## References

- [TP-Link T1600G-18TS V2 documentation](https://www.tp-link.com/us/support/download/t1600g-18ts/v2/)
- [Microsoft Learn — Remotely manage Hyper-V hosts](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/manage/remotely-manage-hyper-v-hosts)
