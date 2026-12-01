# Home SOC Lab

This is a home Security Operations Center I built to practice detection engineering, network security monitoring and incident response against real attacks in a segmented, controlled network.

Status: active build. The detection pipeline works end to end, and the first ATT&CK-mapped detection (ICMP flood, T1498.001) is fully documented. More detections are in progress, and the plan is in the [roadmap](docs/ROADMAP.md).

## Overview

I built this lab to practice the part of SOC work that matters most, which is making sense of what the sensors produce. I launch attacks on one side and detect them on the other through the same IDS-to-SIEM pipeline an enterprise would use. Every rule, config and investigation is in version control, so each detection can be reproduced instead of living in a one-time screenshot.

The lab runs on three mini PCs. One is a bare-metal Kali box, one is a Proxmox host for the victim VMs, and the third is a Proxmox host for the SOC stack. They all connect through UniFi gear that handles the VLAN segmentation with a default-deny policy. Kali attacks deliberately vulnerable targets, a Suricata sensor inspects a passive copy of that traffic, and Wazuh decodes, correlates and alerts on it so I can triage the results.

## Architecture

The network sits behind a UniFi Cloud Gateway Ultra and a USW Lite 8 switch, and the lab is split into two VLANs.

VLAN 20 (10.20.20.0/24) is the attack range:

- MFF #1: Kali on bare metal, plugged into switch port 1
- MFF #2: Proxmox host running the victims (Metasploitable2 and DVWA)

VLAN 30 (10.30.30.0/24) is the SOC segment:

- MFF #3: Proxmox host running the Suricata LXC and the Wazuh VM (manager, indexer and dashboard)

The switch mirrors port 1 to a USB NIC on MFF #3. That NIC sits on a bridge with no IP address and feeds Suricata, which writes its alerts to eve.json. A Wazuh agent on the Suricata LXC ships those alerts to the manager.

Segmentation is a real security control here, not decoration. The firewall isolates the attack range from the SOC segment and from my home network, and it gives the SOC one-way visibility into the range. The attack range can't start connections into the SOC segment, so a compromised target can't reach the monitoring stack. Suricata sits out of band on the mirror, so it only ever sees a copy of the traffic and is never in the path. The Lite 8 only allows one mirror source, so I mirror the port Kali is plugged into. Every attack starts from Kali, so that port sees all traffic going to and from the attacker.

## What this lab covers

- Network segmentation and firewall policy: VLAN design, zone-based rules, least privilege, and rule ordering checked against live hit counters
- Intrusion detection: Suricata on a passive mirror, custom signatures and threshold tuning
- SIEM work: Wazuh log ingestion, custom rules, alert escalation and the dashboard
- Detection engineering: custom rules mapped to MITRE ATT&CK and kept in version control
- Investigation: alert triage, separating true positives from false positives, and writing up each investigation
- Virtualization and Linux: Proxmox VE, LXCs and VMs

## Detections

| ID | Detection | ATT&CK | Tactic | Data source | Status |
|----|-----------|--------|--------|-------------|--------|
| 01 | ICMP flood (denial of service) | [T1498.001](https://attack.mitre.org/techniques/T1498/001/) | Impact | Suricata to Wazuh | Complete |

Detection 01 pairs a custom Suricata rate-threshold signature (sid 1000020) with a custom Wazuh rule (100700) that escalates the event to a level 12 alert tagged T1498.001. I validated it end to end, from launching the flood to seeing the alert in the dashboard. I also had to tune the threshold around a real sensor limit, packet loss on the mirror, and I recorded the before and after.

The writeup is in [investigations](investigations/). The rules are in [detections/suricata/local.rules](detections/suricata/local.rules) and [detections/wazuh/local_rules.xml](detections/wazuh/local_rules.xml), and the ATT&CK coverage layer is in [mitre](mitre/).

Next up are a SYN flood, an HTTP flood against DVWA, a slow-rate attack, and Windows and Active Directory detections using Sysmon.

## Repository layout

- configs: copies of the configs running in the lab (Suricata, the sensor's Wazuh agent, and a UniFi firewall screenshot)
- detections: custom Suricata and Wazuh rules, plus a folder for future Sigma rules
- docs: the roadmap and lessons learned
- investigations: one writeup per detection
- mitre: the ATT&CK Navigator coverage layer
- scripts: helper scripts (none yet)

## Tools

- Virtualization: Proxmox VE 9
- Networking: UniFi Cloud Gateway Ultra and USW Lite 8 (VLANs, zone-based firewall, port mirroring)
- Network IDS: Suricata 7.0.10
- SIEM: Wazuh 4.14 (manager, indexer and dashboard)
- Attacker: Kali Linux
- Targets: Metasploitable2 and DVWA
- Frameworks: MITRE ATT&CK and ATT&CK Navigator

## Limitations

I want to be upfront about what the lab can't do yet.

- It only covers network detection right now. Host telemetry and Windows/Active Directory are the next build.
- Monitoring runs through a passive port mirror on a USB 2.0 capture adapter, which drops packets under heavy load. Detection thresholds are tuned to what that path actually delivers, not to theoretical rates.
- Every attack comes from one Kali box, so I haven't tested against a real distributed attack yet, and any rule that keys on one source address hasn't been tried against traffic spread across many sources.
- The mirror only copies Kali's switch port. Traffic between two victims, or from a victim out to the internet, never reaches Suricata.

This is a personal learning and portfolio project, built and maintained by [Chris Giamalis](https://github.com/ChrisGiamalis).
