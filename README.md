# Home SOC Lab

A self-built, network-segmented home Security Operations Center for practicing **detection engineering**, **network security monitoring**, and **incident response** against real attacks in a controlled environment.

> **Status:** Active build. The detection pipeline is complete and validated end to end, with the first ATT&CK-mapped detection (ICMP flood, T1498.001) fully documented. Additional detections are in progress; see [`ROADMAP.md`](docs/ROADMAP.md).

---

## Overview

This lab exists to demonstrate the work a SOC analyst actually does, which is interpreting what sensors produce. Attacks are generated on one side and detected on the other through the same intrusion-detection-to-SIEM pipeline an enterprise relies on. Every rule, configuration, and investigation is version-controlled so detections are reproducible rather than one-time screenshots.

The lab runs on three mini PCs. One is a bare-metal Kali box, one is a Proxmox host for the victim VMs, and the third is a Proxmox host for the SOC stack. They all connect through UniFi gear that handles the VLAN segmentation with a default-deny policy. An attacker host launches attacks at deliberately vulnerable targets; a Suricata sensor inspects a passive mirror of that traffic; and a Wazuh SIEM decodes, correlates, alerts, and presents the results for triage.

## Architecture

```mermaid
flowchart LR
  net[Internet] --> ucg[UniFi Cloud Gateway Ultra]
  ucg --> sw[USW Lite 8]

  subgraph VLAN20["VLAN 20: Attack Range (10.20.20.0/24)"]
    kali["MFF #1: Kali attacker (bare metal)"]
    victim["MFF #2: Proxmox victims<br/>Metasploitable2 / DVWA"]
  end

  subgraph VLAN30["VLAN 30: SOC Management (10.30.30.0/24)"]
    suri["MFF #3: Suricata LXC"]
    wazuh["MFF #3: Wazuh VM<br/>manager + indexer + dashboard"]
  end

  sw -->|port 1| kali
  sw --> victim
  sw -. "mirror of port 1 (Kali)<br/>USB NIC, no-IP bridge" .-> suri
  suri -->|eve.json via Wazuh agent| wazuh
```

Segmentation is a security control, not decoration. A default-deny firewall policy isolates the attack range from the SOC segment and the home network, and grants the SOC one-way visibility into the range. The attack range cannot initiate into the SOC segment, so a compromised target cannot reach the monitoring stack. The Suricata sensor sits out of band on a switch port mirror, inspecting a copy of the traffic without being in the path. The Lite 8 only allows one mirror source, so I mirror the port Kali is plugged into. Every attack starts from Kali, so that port sees all traffic going to and from the attacker.

## What this demonstrates

- **Network segmentation and firewall policy**: VLAN design, zone-based rules, least privilege, and rule-ordering discipline verified with live hit counters.
- **Intrusion detection and network security monitoring**: Suricata deployment on a passive tap, custom signatures, and threshold tuning.
- **SIEM administration**: Wazuh log ingestion, custom rules and decoders, alert escalation, and dashboards.
- **Detection engineering**: custom rules mapped to MITRE ATT&CK, authored and version-controlled as detection-as-code.
- **Incident response and investigation**: alert triage, true-versus-false-positive analysis, post-incident log analysis with `jq` and network-flow correlation, and formal IR reporting.
- **Virtualization and Linux administration**: Proxmox VE, LXC and VM management.

## Detections

| ID | Detection | ATT&CK | Tactic | Data source | Status |
|----|-----------|--------|--------|-------------|--------|
| 01 | ICMP Flood (Denial of Service) | [T1498.001](https://attack.mitre.org/techniques/T1498/001/) | Impact | Suricata → Wazuh | Complete |

**Detection 01: ICMP Flood** pairs a custom Suricata rate-threshold signature (`sid:1000020`) with a custom Wazuh escalation rule (`id 100700`) that raises the event to a level 12 alert tagged T1498.001. It was validated end to end, from launching the flood to the alert appearing in the dashboard, and the threshold was tuned against a real sensor constraint (packet loss on the capture tap) with before-and-after results recorded. The full writeup and IR report are in [`investigations/`](investigations/). The rules themselves are in [`detections/suricata/local.rules`](detections/suricata/local.rules) and [`detections/wazuh/local_rules.xml`](detections/wazuh/local_rules.xml), and the ATT&CK coverage layer is in [`mitre/`](mitre/).

Additional detections (SYN flood, HTTP flood, slow-rate, and Windows/Active Directory telemetry via Sysmon) are planned and tracked in [`ROADMAP.md`](docs/ROADMAP.md).

## Repository structure

```
home-soc-lab/
├── README.md
├── configs/
│   ├── suricata-lxc/   # suricata.yaml + the sensor's Wazuh agent ossec.conf
│   └── unifi/          # firewall policy reference
├── detections/
│   ├── suricata/       # local.rules (custom signatures)
│   ├── wazuh/          # local_rules.xml (custom escalation rules)
│   └── sigma/          # vendor-neutral rules (host detections, planned)
├── docs/               # ROADMAP.md, lessons-learned.md
├── investigations/     # one writeup per detection, plus IR reports
├── mitre/              # ATT&CK Navigator coverage layer
└── scripts/            # sanitization and helper scripts (planned)
```

## Tech stack

| Layer | Tools |
|-------|-------|
| Virtualization | Proxmox VE 9 |
| Networking | UniFi Cloud Gateway Ultra, USW Lite 8 (VLANs, zone-based firewall, port mirroring) |
| Network IDS | Suricata 7.0.10 |
| SIEM | Wazuh 4.14 (manager, indexer, dashboard) |
| Offensive | Kali Linux |
| Vulnerable targets | Metasploitable2, DVWA |
| Frameworks | MITRE ATT&CK + Navigator |

## Roadmap

The detection pipeline and the first detection are complete. Next, in priority order: a SYN flood detection (TCP protocol-state matching), an HTTP flood against DVWA (application-layer behavioral analysis), and a Windows domain with Sysmon to unlock host and Active Directory detections. Full detail in [`ROADMAP.md`](docs/ROADMAP.md).

## Limitations

Stated plainly, because knowing the limits of your own tooling is part of the work:

- The lab currently covers **network detection**; host and Windows/Active Directory telemetry are the next build, not yet present.
- Monitoring is via a **passive port mirror on a USB 2.0 capture adapter**, which drops packets under heavy load, so detection thresholds are tuned to what the observation path actually delivers rather than to theoretical rates.
- Attacks are **single-source**. Everything comes from one Kali box, so I haven't tested against a real distributed attack yet, and any rule that keys on one source address hasn't been tried against traffic spread across many.
- The mirror only copies Kali's switch port. Traffic between two victims, or from a victim out to the internet, never reaches Suricata.

*A personal learning and portfolio project. Built and maintained by [Chris Giamalis](https://github.com/ChrisGiamalis).*
