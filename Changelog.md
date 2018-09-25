## Technology Preview 1.0

### General differences

- All services run in their own docker containers.
- Support for Ubuntu 16.04 and CentOS 7.
- Removed the need for any GUI components.
- All management of Sensors is now centralized.
- Sensors will "self heal" every 15 minutes.
- No longer utilize AutoSSH for communication. Replaced with SSL.

### What hasn't been added yet?

- Snort support. 
- Sguil support.
- PCAP support.


### Suricata

- Suricata now runs in a docker container.
- We now use AF_Packet instead of pf_ring for packet acquisition.
- General tweaking of settings is now located in the specific sensor sls file.
- New location for suricata.yaml

### Bro

- Bro now runs in a docker container.
- Bro now uses AF_Packet for packet acquisition.
- SMB, JA3, and JA3S are now enabled by default.
- Support for CPU pinning.

### Community Bro

- Added Community Bro 1.0.0 to Security Onion.
- Community Bro runs in a docket container.
- Community Bro uses AF_Packet for packet acquisition. 

### Logstash

- Default policies are now contained inside the docker container.
- Filebeat and SSL are used to get events from sensors.