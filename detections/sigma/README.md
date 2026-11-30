# Sigma rules

Once the Windows VM and Sysmon are running, I'll write the host-based detections here as Sigma rules so they aren't tied to Wazuh. Detection 01 is a network detection (a Suricata signature plus a Wazuh rule), so it doesn't have a Sigma version.
