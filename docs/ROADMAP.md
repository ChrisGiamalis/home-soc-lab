# Roadmap

The detections are what matter in this lab. Infrastructure work only makes this list if it protects what I've already built or unlocks a new detection. The goal is ten documented detections mapped to MITRE ATT&CK.

## Detections

In the order I plan to build them:

| # | Detection | ATT&CK | What I'm practicing | Status |
|---|-----------|--------|---------------------|--------|
| 01 | ICMP flood | T1498.001 | Rate thresholds and tuning to a lossy sensor | Complete |
| 02 | SYN flood | T1499.001 | Matching on TCP protocol state | Planned |
| 03 | HTTP flood against DVWA | T1499.002 | Behavioral detection at the application layer | Planned |
| 04 | Slowloris slow-rate attack | T1499 | Connection-state monitoring, and documenting a sensor blind spot | Planned |
| 05+ | Windows and Active Directory | Various | Host telemetry from Sysmon and Windows audit logs | Waiting on the Windows VM |

## Supporting work

### Windows telemetry

This is the biggest gap right now. The lab is all Linux, and most SOC detection work happens on Windows.

- Windows 10/11 victim VM on MFF #2 with Sysmon (SwiftOnSecurity or sysmon-modular config) and a Wazuh agent
- Tune the Windows Advanced Audit Policy
- Later on, a Windows Server VM running AD for domain detections
- A narrow firewall allow from VLAN 20 to 10.30.30.20 on TCP 1514 and 1515, above Block-Range-to-SOC, so agents on the victims can report in. I'm documenting this as an accepted risk.

### Protecting what's already built

- Scheduled vzdump backups of the Wazuh VM and Suricata LXC to external storage, plus one test restore to prove they work
- The rest of the configs in the configs folder (the Wazuh manager's ossec.conf, the promiscuous mode unit, Proxmox /etc/network/interfaces, and a redacted UniFi export)
- A smartctl check of the SOC host's disk
- SSH keys from my laptop to every host, with the key passphrase stored in Bitwarden, so a forgotten password isn't a lockout

### Making the telemetry trustworthy

- NTP on every host and guest, since clock drift quietly breaks correlation across sources
- Wazuh archives turned on, so I can tell the difference between a rule that missed and telemetry that never showed up
- An index retention policy that deletes wazuh-alerts and wazuh-archives indices after about 30 days
- Vulnerability Detection, SCA and FIM data showing up for each agent

### Network hardening

- Move the trunk's native VLAN off VLAN 1 to an unused VLAN (999) to cut down double-tagging risk
- Test isolation with real traffic and save the outputs and hit-counter screenshots here
- A Tailscale subnet router in VLAN 30 for remote access, with ACLs that keep remote sessions out of VLAN 20 by default

### Later

- Atomic Red Team for repeatable per-technique testing, then MITRE Caldera
- Pi-hole and Unbound for local DNS, with query logs going into Wazuh for C2 detection
- A Cowrie honeypot on VLAN 20 feeding Wazuh
- A VLAN 25 flex segment for comparing same-VLAN and cross-segment attacks, once the core pipeline is stable
