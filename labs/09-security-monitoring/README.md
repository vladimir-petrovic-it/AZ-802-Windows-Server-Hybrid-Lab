# Lab 09 — Windows Server Monitoring and Performance Troubleshooting

**24 December 2026 · Functional validation and retention passed.** A controlled PowerShell worker accounted for 49.77 percentage points of the 50.84% mean CPU usage on a two-vCPU guest. CPU usage returned to 0.45% after the worker exited. The test demonstrated process attribution and recovery. It did not establish CPU saturation or service degradation.

## Environment and collection

From MGMT01, an administrator used Kerberos PowerShell remoting to manage LAB-SRV01, a Windows Server 2025 Core guest with 2 GB assigned. Before comparing timestamps, we checked UTC on both machines and changed the guest from Pacific Standard Time to Central Europe Standard Time. The guest still reported the VM IC time provider at pre-check. Domain time alignment requires separate review.

The host had 2.59 GB free. MGMT01 reported a memory warning with 3,763 MB demand against a 2,560 MB maximum. We limited the test to one CPU worker on LAB-SRV01 and left VM memory settings unchanged.

The SYSTEM counter collector sampled every five seconds. The five-minute run limit stopped each collection automatically. Six-digit numbering preserved both binary logs. Append, circular logging and overwrite were off.

```powershell
# LAB-SRV01 — recorded collector configuration
$Name = 'PetrovicInfra-Performance-Baseline'
$LogPath = 'C:\PerfLogs\PetrovicInfra'
$Counters = @(
    '\Processor(_Total)\% Processor Time'
    '\System\Processor Queue Length'
    '\Memory\Available MBytes'
    '\Memory\Pages/sec'
    '\PhysicalDisk(_Total)\Avg. Disk sec/Read'
    '\PhysicalDisk(_Total)\Avg. Disk sec/Write'
    '\PhysicalDisk(_Total)\Disk Transfers/sec'
    '\Network Interface(*)\Bytes Total/sec'
    '\Process(*)\% Processor Time'
    '\Process(*)\ID Process'
    '\Process(*)\Working Set'
    '\Process(*)\Working Set - Private'
)
logman create counter $Name -c @Counters -si 00:00:05 -rf 00:05:00 -f bin -max 20 -v nnnnnn -o "$LogPath\Baseline"
logman query $Name
```

## Baseline and data quality

The first capture ran across midnight on 23–24 December. All eight system-level series had 61 valid samples each. A brief peak should be interpreted alongside the mean and the queue length.

| Counter | Minimum | Mean | Maximum |
|---|---:|---:|---:|
| CPU (%) | 0 | 1.50236 | 22.72438 |
| Processor queue | 0 | 0.03279 | 2 |
| Available memory (MB) | 762 | 850.62295 | 862 |
| Pages/s | 0 | 2.60552 | 138.90372 |
| Disk read (ms) | 0 | 0.04 | 1.49 |
| Disk write (ms) | 0 | 0.68 | 4.17 |
| Transfers/s | 0 | 2.15953 | 22.56561 |
| Network (bytes/s) | 0 | 490.88882 | 13453.275 |

- Copying `Baseline_000001.blg` with `Copy-Item -FromSession` raised `Buffer cannot be null`. Both main streams were 917,504 bytes with identical SHA-256 hashes. The alternate streams had matching lengths of 112 and zero bytes. Their contents were not independently hashed. The zero-length stream is a possible trigger.
- `Import-Counter` reported 60 errors. Of 17,324 readings, 15,736 were valid. All 1,588 invalid readings had status `0x800007D1` (No Instance), consistent with transient processes. Filtering on status 0 or 1 preserved the valid readings.
- The second capture also reported 60 import errors. Their individual codes were not verified. All 61 total CPU readings and ten steady-state process matches were usable.

## Controlled CPU test

After starting the collector with `logman start $Name`, we waited 30 seconds and launched one PowerShell process with a 60-second square-root loop and a 75-second safety timeout. PID 400 ran from 00:43:12.856 to 00:44:14.904 local time and exited with code 0. We excluded five seconds at either end of the steady interval and allowed five seconds after exit before counting recovery.

| Phase | Samples | Min CPU | Mean CPU | Max CPU |
|---|---:|---:|---:|---:|
| Before | 7 | 0% | 0.41% | 0.85% |
| Transition | 3 | 40.02% | 48.70% | 55.92% |
| During | 10 | 50.32% | 50.84% | 51.44% |
| Recovery | 41 | 0% | 0.45% | 1.11% |

For each timestamp, we matched `ID Process = 400` to the CPU counter for the same process instance. All ten matches identified PowerShell. Dividing the raw mean of 99.54% by two logical processors gave 49.77% of guest capacity. This explains about 98% of measured CPU use during the steady interval.

The initial analysis failed before execution with `EmptyPipeElement`. Capturing the output of the PowerShell `foreach` statement in an array before piping it to `Format-Table` fixed the parser error. The existing BLG was sufficient.

## Event correlation and recovery

During the baseline, System recorded five service transitions (7036), including Performance Logs & Alerts starting. Security recorded three logons (4624), three special privilege assignments (4672) and four logoffs (4634). Application returned no matches.

During 00:42:40–00:47:45, the only System result was WaaSMedicSvc stopping at 00:43:31 (7036). Application returned no matches. Process Creation was set to No Auditing and no 4688 event was available for PID 400 (`0x190`). Attribution rests on the performance counters. No audit policy was changed.

The local MGMT01 view **PetrovicInfra - Server Health** covered Critical, Error and Warning events in System and Application over 24 hours. Its six warnings and one update error were local to the management machine.

At 00:57:19–00:57:29, CPU averaged 1.06%, the queue stayed at zero and 846 MB remained available. PID 400 was absent, both collectors were stopped and EventLog, Winmgmt and pla were running. We retained the collector, both 896 KiB originals, the verified MGMT01 copy of the first log, the custom view and the corrected guest time zone. Host time zone verification and the MGMT01 memory warning remain open. Azure Arc is the next planned lab.
