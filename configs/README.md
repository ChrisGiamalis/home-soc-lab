# Configs

These are cleaned-up copies of the configs actually running in the lab. If I ever have to rebuild something, I want to copy files back instead of trying to remember what I did.

suricata-lxc/suricata.yaml is the Suricata 7.0.10 config from the sensor LXC (10.30.30.21). HOME_NET is 10.20.20.0/24 and EXTERNAL_NET is any, since the attacker and the victims share that subnet. af-packet listens on eth1, the capture interface on the mirror bridge.

suricata-lxc/ossec.conf is the Wazuh agent config on the sensor, not the manager's config. It ships /var/log/suricata/eve.json to the manager at 10.30.30.20 as JSON.

unifi/firewall-rules.png is a screenshot of the UniFi firewall policy table for reference.

Still to add: the Wazuh manager's ossec.conf, the systemd unit that keeps promiscuous mode on, /etc/network/interfaces from both Proxmox hosts (including the no-IP vmbr1 mirror bridge), and a redacted UniFi export.

Raw UniFi backups (.unf files) and the Wazuh install tarball never go in this repo, because both contain credentials. The .gitignore blocks them.
