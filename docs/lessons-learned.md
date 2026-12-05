# Lessons Learned

These are the things that cost me the most time while building the lab, and what I do differently now.

## Architecture and monitoring

The infrastructure isn't the portfolio. The value is in documented detections, ATT&CK mapping and investigation writeups. Realizing that early changed how I spent the rest of my time on the project, toward detections and documentation instead of more infrastructure.

Traffic between VMs on the same host never reaches the gateway. When two VMs on one hypervisor talk to each other, that traffic never touches the physical switch, so firewall rules on the gateway can't give the SOC any visibility into it. Port mirroring or host-based log collection is the only way to see it. This was the most important design lesson in the build, because it decides where monitoring has to live.

Firewall rule order matters. In UniFi, an allow rule placed above a block rule quietly turns the block into dead code. The rule still shows up in the list, but it never gets evaluated. I now check behavior with the hit counters instead of trusting how the list reads.

## Platform and install

Check the Proxmox version before following any guide. Proxmox VE 9 (trixie) uses different repository paths and source file formats than VE 8 (bookworm), so a guide written for one can fail on the other. On a fresh PVE 9 host, switching to DHCP also failed with a missing /sbin/dhclient until I installed isc-dhcp-client. Debian 13 deprecated it, but ifupdown2 still depends on it.

Promiscuous mode in an LXC needs the systemd unit changed. It wouldn't survive a reboot until I removed After=network.target from the unit. With that dependency in place, the setting just silently never applied.

Check the actual disk allocation after an Ubuntu LVM install. The default only allocated 29 GB of a 58 GB disk. That crashed the Wazuh indexer, broke directory permissions, and left the OpenSearch default admin credentials in place. It happened again on a later rebuild with the same split, so it's a repeatable default and not a one-off.

Read the installer log, not the symptom. The Wazuh all-in-one installer rolls everything back when it fails, so when the manager wouldn't start, the only error I could see was "Unit wazuh-dashboard.service not found." The real cause was the ERROR line in /var/log/wazuh-install.log. Rerunning over a partial install also needs the -o flag.

A Secure Boot error is a firmware settings problem before it's a disk problem. The SOC host, which had been running fine, stopped at "Verification failed: (0x1A) Security Violation." That message comes from shim, the signed first-stage bootloader. It means Secure Boot was enforcing and the next stage in the boot chain failed its signature check. Disabling Secure Boot in the BIOS got the host booting again. Since nothing on the disk had changed, the likely cause is the BIOS reverting to Lenovo's defaults, which enable Secure Boot, possibly because of a weak CMOS battery. After any unexpected BIOS change, I check the system clock and NTP sync, the boot order and the capture NIC, then rerun an end-to-end test alert before trusting the pipeline again.

## Detection and tuning

Confirm which interface the sensor is bound to, and identify the capture NIC by its MAC address. Suricata bound to eth0 instead of the capture NIC and ran for over an hour looking at the wrong traffic. The USB NIC's interface name also changed between rebuilds, so I identify it by MAC and confirm the bind before trusting any result.

Tune thresholds to the observation path, not the theory. My ICMP flood threshold had to drop from 500 to 50 packets in 5 seconds, because packet loss on the mirror and the USB 2.0 capture adapter meant the higher value never triggered. The right threshold reflects what the sensor actually receives, not the raw rate the attacker sends.

## Triage and investigation

Identify every alert by three fields before drawing a conclusion: the rule ID, the source or agent, and the event type. Two red herrings looked like my detection firing. One was a rootcheck scan running on the sensor's own host, and the other was Suricata stream reassembly noise from the lossy mirror. Checking those three fields is how I ruled both out.

Account for time zones when correlating sources. The sensor logs in UTC while the dashboard shows local time, so the same event appears with two different timestamps. Matching raw logs to dashboard events means accounting for that offset, which is another reason to keep NTP running on every host.

## Process

Set up credential management first. I lost access to things more than once early on, so now I set up the password manager before building any new machine.

That lesson didn't fully stick. When the SOC host failed to boot, I realized I no longer had the passwords for any of the lab machines. A lockout like that doesn't call for a rebuild. With physical access, any Linux host can be recovered by booting with init=/bin/bash from GRUB and resetting root. From there, a Proxmox host can reset its LXC passwords directly, and the Wazuh installer keeps its generated passwords in wazuh-install-files.tar. The episode is also a reminder of why that works: physical access means root unless the bootloader is password protected and the disk is encrypted. Every credential now goes into the password manager before I apply it, and SSH keys handle day-to-day access so that a forgotten password is an inconvenience, not a lockout.

Verify against reality. The loudest symptom kept pointing away from the real cause. I now check the actual Proxmox version, the actual disk allocation, the actual interface by MAC, and the actual UniFi interface instead of relying on generic documentation.

The common thread in all of this is to read the real error instead of the loudest one, verify things instead of trusting the environment, tune to what the sensor actually sees, and treat documenting the failure as part of the work.
