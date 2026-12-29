# LL-006 — MikroTik RouterOS Boot Failure and Recovery

- **Lessons Learned ID:** LL-006
- **Project:** CyberTron Enterprise — Network Infrastructure
- **Incident date:** 21 August 2026
- **Record date:** 2026-12-29 
- **Revision:** 2 — expanded recovery and validation evidence
- **Hardware:** MikroTik RB960PGS (hEX PoE), Router #2
- **Status:** Functional recovery verified; extended reliability checks open
- **Method:** CompTIA A+ six-step troubleshooting methodology

---

## Incident Summary

A second-hand MikroTik RB960PGS labelled **NOT BOOTING** powered on and established an Ethernet link, but did not provide DHCP or respond to management discovery. The device exhibited repeated restart symptoms (clicking noise with lights flashing off) at approximately one-minute intervals.

A conventional factory reset did not restore operation. I escalated to the vendor's network recovery mechanism (Etherboot and Netinstall), performed a clean installation of RouterOS 7.21.5 Long-term and verified normal startup, WAN addressing, external IP connectivity and DNS resolution.

The original repeating boot-loop symptoms were no longer observed during the recorded validation. The exact initiating fault was not conclusively established.

---

## 1. Identify the Problem

I connected the router directly to a Windows administration laptop through `ether2`.

| Observation | Initial result |
|---|---|
| Power supply | Adequate, per my own confirmation |
| PWR and USR LEDs | Illuminated |
| Ethernet link | Present on ether2 |
| WinBox Neighbors | Device not discovered |
| Browser management | Unsuccessful |
| Windows DHCP | APIPA (169.254.x.x) |
| Boot behaviour | Clicking and LED cycling approximately every minute |

The initial browser attempt used the previous router's DHCP-assigned laptop address (given by previous owner) rather than the default MikroTik management address. The correct default address was `192.168.88.1`.

An observed `netstat` entry in `SYN_SENT` state was also unrelated to the router management address. It established only that a TCP connection had been attempted, not that the router was responding.

> Power and Ethernet link indicators do not establish that the operating system or its network services have started successfully.

---

## 2. Establish a Theory of Probable Cause

I considered the following fault domains before attempting a destructive recovery:

- Incorrect or stale client IP addressing.
- Missing DHCP service or an unusable RouterOS configuration.
- Failed RouterOS startup or a boot-related software problem (previous owner mentioned this possibility).
- RouterBOOT or flash-storage issues.

The recurring click and LED sequence suggested a boot loop. A watchdog-triggered restart was a plausible explanation for the approximately one-minute interval, but no diagnostic log established that mechanism.

The power supply was adequate and was not considered a contributor to the fault.

---

## 3. Test the Theory to Determine the Cause

### Windows network diagnostics

```cmd
ipconfig
ipconfig /renew
```

`ipconfig` showed an APIPA address, indicating that Windows had not obtained a DHCP lease. The DHCP renewal attempt timed out.

WinBox MAC discovery remained unsuccessful. This reduced the likelihood that the problem was simply an incorrect management IP address.

### Conventional configuration recovery

A normal physical factory reset was attempted. It did not restore WinBox discovery.

| Diagnostic test | Outcome |
|---|---|
| Physical link | Present |
| DHCP renewal | Timed out |
| WinBox MAC discovery | Failed |
| Normal factory reset | Failed to restore discovery |
| Repeating restart symptoms | Persisted during initial investigation |

These results justified escalating beyond routine addressing and configuration recovery. They did not conclusively identify corrupted RouterOS, flash failure or a defective bootloader.

---

## 4. Establish a Plan of Action and Implement the Solution

### Recovery strategy

A factory reset clears the configuration but does not reinstall RouterOS. Netinstall provides a network-based OS installation path when normal startup or management is unavailable.

I used the Etherboot/Netinstall recovery approach rather than repeatedly attempting a factory reset or an in-place upgrade.

The recovery setup specified in the original troubleshooting session was:

```text
Windows administration laptop
    Ethernet: 192.168.88.2/24
    Gateway and DNS: blank
               |
         Direct Ethernet
               |
      ether1 (boot port)
               |
       MikroTik RB960PGS

Netinstall client address: 192.168.88.3
Netinstall utility: 7.21.5
RouterOS package: routeros-7.21.5-mipsbe.npk
```

The documented procedure called for isolating the link, disabling other network adapters, running Netinstall as administrator, enabling network booting and holding RESET through the USR LED sequence to enter Etherboot. The backup RouterBOOT path was recommended; the exact bootloader copy used and every individual preparation setting were not independently recorded.

### Recovery breakthrough

Netinstall detected the RB960PGS with status `Ready` and architecture `mipsbe`. This demonstrated a functioning network recovery path despite failure of normal startup.

Initially, Netinstall reported `No packages in this directory`. The utility alone was insufficient: the architecture-specific RouterOS installation package also had to be available.

The correct RouterOS 7.21.5 MIPSBE package was selected with the following options, as recorded in the historical screenshot interpretation:

| Option | Setting |
|---|---|
| RouterOS package | 7.21.5 mipsbe |
| Keep old configuration | Unchecked |
| Apply default config | Checked |
| Auto reboot | Reboot after installation |

The clean installation completed successfully and RouterOS management access returned. The default LAN bridge, DHCP server, DNS service, WAN DHCP client, NAT and default firewall configuration were restored.

---

## 5. Verify Full System Functionality and Implement Preventive Measures

### System validation

The historical troubleshooting session prescribed the following RouterOS inspection commands:

```routeros
/system resource print
/system routerboard print
/system health print
/interface ethernet print
/log print
```

The subsequent screenshot interpretations recorded:

| Check | Recorded result |
|---|---|
| RouterOS | 7.21.5 Long-term |
| Management access | Restored |
| CPU | MIPS 74Kc, 800 MHz |
| RAM | 128 MiB |
| Storage | 16 MiB detected |
| Interfaces | ether1–ether5 and SFP detected; ether2 running |
| Input voltage | 19.7 V |
| Temperature | 50°C |
| Logs | Normal reboot, interface and login activity; no obvious recurring crash |
| Original boot-loop symptoms | No longer observed during validation |

The expected `bad-blocks` field was absent from the resource output, so flash-storage health was not established. Interface enumeration does not constitute a functional test of every physical port.

### WAN connectivity and DNS

With the upstream network connected to `ether1`, the following checks were recorded:

```routeros
/ip dhcp-client print
/ping 8.8.8.8 count=5
/ping mikrotik.com count=5
```

| Test | Result |
|---|---|
| WAN DHCP | IPv4 lease successfully acquired on ether1 |
| External IP reachability | 5/5 replies; 0% packet loss |
| External hostname reachability | 5/5 replies; 0% packet loss |
| DNS resolution | Successful, demonstrated by hostname ping |

The hostname test verified name resolution and ICMP reachability, not every application protocol or long-term network performance.

### Separate RouterBOOT finding

The successful RouterOS installation did not automatically update the bootloader.

| Firmware component | Observed version |
|---|---|
| RouterOS | 7.21.5 Long-term |
| RouterBOOT factory-firmware | 3.34 |
| RouterBOOT current-firmware | 3.34 |
| RouterBOOT upgrade-firmware | 7.21.5 |

The following corrective sequence was recommended:

```routeros
/system routerboard upgrade
/system reboot
/system routerboard print
```

The final `current-firmware` value is not captured in the available transcript. Completion of the upgrade must therefore not be assumed.

### Preventive actions and outstanding validation

- [ ] Verify final RouterBOOT version.
- [ ] Complete and record three controlled reboot cycles.
- [ ] Observe extended runtime and review logs for spontaneous resets or storage errors.
- [ ] Confirm administrator account hardening before operational deployment.
- [ ] Create and securely retain the post-recovery configuration export and binary backup.
- [ ] Establish flash-storage health if appropriate diagnostic evidence becomes available.

The original session recommended the following backup commands; execution and successful retrieval are not documented for this specific device:

```routeros
/export file=post-netinstall-7.21.5
/system backup save name=post-netinstall-7.21.5
```

Keep backup files private; do not commit configuration exports containing sensitive information or binary backups to a public repository.

---

## 6. Document Findings, Actions and Outcomes

### Outcome

Router #2 was recovered from its observed boot-loop condition using Etherboot and Netinstall. RouterOS 7.21.5 Long-term was running, management access was restored, WAN DHCP succeeded, and both five-packet connectivity tests completed with zero packet loss.

The evidence supports **successful functional recovery**, not definitive root-cause identification, a completed RouterBOOT upgrade or proven long-term hardware reliability.

### Key Lessons Learned

1. **Physical link is not system health.** A powered device with Ethernet carrier may still have a failed OS startup or unavailable network services.
2. **Interpret addressing evidence in context.** APIPA and DHCP timeout help narrow the fault domain; neither proves firmware corruption.
3. **Distinguish configuration reset from OS recovery.** Repeating a failed reset does not substitute for a clean installation when the evidence warrants escalation.
4. **Verify recovery prerequisites.** The correct boot port, isolated network, appropriate architecture and actual RouterOS package are essential.
5. **Separate RouterOS from RouterBOOT.** Check both versions following recovery.
6. **Measure the result.** Verify management, addressing, system state and external connectivity rather than relying on a successful installer message alone.
7. **Record remaining uncertainty.** A successful fix does not establish the exact initiating fault or guarantee extended hardware reliability.

---

## Evidence and Traceability

This is a retrospective engineering record reconstructed on 29 December 2026 from:

- The recovered August 2026 troubleshooting transcript, `Router#2 Possible BOOT issue(1).txt`. Candidate-reported observations include APIPA, DHCP renewal timeout, unsuccessful reset and recurring click/LED cycling. Netinstall and post-recovery results are documented through the historical assistant's interpretation of screenshots; the original image files and raw terminal output are not included in the available transcript.
- The consolidated `CyberTron_MikroTik_Application_Evidence_v3.md`, revision 3, which reconciles the transcript and the October 2026 repository snapshot.
- Operator confirmation that the power supply was adequate and was not a contributor.

Transcript locations (supplied text line numbering):

| Evidence | Lines |
|---|---|
| Initial symptoms, addressing, DHCP and failed reset | 2–104 |
| Recovery setup and observed boot-loop symptoms | 106–278 |
| Netinstall detection and package selection | 279–374 |
| Successful installation and system inspection | 376–455 |
| RouterBOOT finding and recommended checks | 456–506 |
| WAN validation, boot-loop outcome and backup recommendation | 510–535 |

Two isolated `Failed` entries precede positive Netinstall screenshot interpretations; their meaning is unclear. No specific failed installation attempt is inferred from them.

Unique device identifiers, administrative workstation paths and the actual upstream DHCP lease address have been omitted from this public-facing record. Recovery-only example addresses are retained to explain the method.

### Related Repository Records

- [BL-004 — MikroTik Migration and Testing](../03-Build-Logs/BL-004-MikroTik-Migration-and-Testing.md)
- [ADR-008 — MikroTik Router Implementation](../02-Architecture-Decision-Records/ADR-008-MikroTik-Router-Implementation.md)
- [CyberTron Network Baseline](../01-Architecture/CyberTron-Network-Baseline-v2.0.md)
- [LL-005 — Hyper-V Network Failure and Recovery](LL-005-Hyper-V-Network-Recovery.md)

The later gateway commissioning records support broader CyberTron networking capability but do not establish that Router #2 became the production lab gateway.

---

## Status

**Functional recovery verified. Extended validation and preventive actions remain open.**
