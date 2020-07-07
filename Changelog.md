**NOTE! The information below has been copied to https://securityonion.readthedocs.io/en/2.0/release-notes.html.**

## Hybrid Hunter Beta 1.4.0 - Beta 3

### Changes:

- Complete overhaul of the way we handle custom and default settings and data. You will now see a default and local directory under the saltstack directory. All customizations are stored in local.
- The way firewall rules are handled has been completely revamped. This will allow the user to customize firewall rules much easier. 
- Users can now change their own password in SOC.
- Hunt now allows users to enable auto-hunt. This is a toggle which, when enabled, automatically submits a new hunt when filtering, grouping, etc.
- Title bar now reflects current Hunt query. This will assist users in locating a previous query from their browser history.
- Zeek 3.0.7
- Elastic 7.7.1
- Suricata can now be used for meta data generation.
- Suricata eve.json has been moved to `/nsm` to align with storage of other data.
- Suricata will now properly rotate its logs.
- Grafana dashboards now work properly in standalone mode.
- Kibana Dashboard updates including osquery, community_id.  
- New Elasticsearch Ingest processor to generate community_id from any log that includes the required fields.  
- Community_id generated for additional logs: Zeek HTTP/SMTP/ , Sysmon shipped with Osquery or Winlogbeat.  
- Major streamlining of Fleet setup & configuration - no need to run a secondary setup script anymore. 
- Fleet Standalone node now includes the ability to set a FQDN to point osquery endpoints to. 
- Distributed installs now support ingesting Windows Eventlogs via Winlogbeat - includes full parsing support for Sysmon.
- SOC Downloads section now includes a link to the supported version of Winlogbeat.     
- Basic syslog ingestion capability now included.
- Elasticsearch index name transition fixes for various components.
- Updated URLs for pivot fields in Kibana.
- Instances of `hive` renamed to `thehive`. 
 
### Known Issues:

- The Hunt feature is currently considered "Preview" and although very useful in its current state, not everything works. We wanted to get this out as soon as possible to get the feedback from you! Let us know what you want to see! Let us know what you think we should call it!
- You cannot pivot to PCAP from Suricata alerts in Kibana or Hunt.
- Navigator is currently not working when using hostname to access SOC. IP mode works correctly.
- Due to the move to ECS, the current Playbook plays may not alert correctly at this time.
- The osquery MacOS package does not install correctly.



## Hybrid Hunter Beta 1.3.0 - Beta 2

### Changes:

- New Feature: Codename: "Onion Hunt". Select Hunt from the menu and start hunting down your adversaries! 
- Improved ECS support.
- Complete refactor of the setup to make it easier to follow.
- Improved setup script logging to better assist on any issues.
- Setup now checks for minimal requirements during install.
- Updated Cyberchef to version 9.20.3.
- Updated Elastalert to version 0.2.4 and switched to alpine to reduce container size.
- Updated Redis to 5.0.9 and switched to alpine to reduce container size.
- Updated Salt to 2019.2.5
- Updated Grafana to 6.7.3.
- Zeek 3.0.6
- Suricata 4.1.8
- Fixes so-status to now display correct containers and status.
- local.zeek is now controlled by a pillar instead of modifying the file directly.
- Renamed so-core to so-nginx and switched to alpine to reduce container size.
- Playbook now uses MySQL instead of SQLite.
- Sigma rules have all been updated.
- Kibana dashboard improvements for ECS.
- Fixed an issue where geoip was not properly parsed.
- ATT&CK Navigator is now it's own state.
- Standlone mode is now supported.
- Mastersearch previously used the same Grafana dashboard as a Search node. It now has its own dashboard that incorporates panels from the Master node and Search node dashboards.
 
### Known Issues:

- The Hunt feature is currently considered "Preview" and although very useful in its current state, not everything works. We wanted to get this out as soon as possible to get the feedback from you! Let us know what you want to see! Let us know what you think we should call it!
- You cannot pivot to PCAP from Suricata alerts in Kibana or Hunt.
- Navigator is currently not working when using hostname to access SOC. IP mode works correctly.
- Updating users via the SOC ui is known to fail. To change a user, delete the user and re-add them. 
- Due to the move to ECS, the current Playbook plays may not alert correctly at this time.
- The osquery MacOS package does not install correctly.


 
  


## Hybrid Hunter Beta 1.2.1 - Beta 1

### Changes:

- Full support for Ubuntu 18.04. 16.04 is no longer supported for Hybrid Hunter.
- Introduction of the Security Onion Console. Once logged in you are directly taken to the SOC.
- New authentication using Kratos.
- During install you must specify how you would like to access the SOC ui. This is for strict cookie security.
- Ability to list and delete web users from the SOC ui.
- The soremote account is now used to add nodes to the grid vs using socore. 
- Community ID support for Zeek, osquery, and Suricata. You can now tie host events to connection logs!
- Elastic 7.6.1 with ECS support.
- New set of Kibana dashboards that align with ECS.
- Eval mode no longer uses Logstash for parsing (Filebeat -> ES Ingest)
- Ingest node parsing for osquery-shipped logs (osquery, WEL, Sysmon).
- Fleet standalone mode with improved Web UI & API access control.
- Improved Fleet integration support.
- Playbook now has full Windows Sigma community ruleset builtin.
- Automatic Sigma community rule updates.
- Playbook stability enhancements.
- Zeek health check. Zeek will now auto restart if a worker crashes.
- zeekctl is now managed by salt.
- Grafana dashboard improvements and cleanup.
- Moved logstash configs to pillars.
- Salt logs moved to /opt/so/log/salt.
- Strelka integrated for file-oriented detection/analysis at scale

### Known issues:

- Updating users via the SOC ui is known to fail. To change a user, delete the user and re-add them. 
- Due to the move to ECS, the current Playbook plays may not alert correctly at this time.
- The osquery MacOS package does not install correctly.


## Hybrid Hunter Alpha 1.1.4 - Feature Parity Release

### Changes:

- New Logstash pipeline setup. Now uses multiple pipelines.
- New Master + Search node type and well as a Heavy Node type in the install. 
- Change all nodes to point to the docker registry on the Master. This cuts down on the calls to dockerhub.
- Zeek 3.0.1
- Elastic 6.8.6
- New SO Start | Stop | Restart scripts for all components (eg. `so-playbook-restart`)
- BPF support for Suricata (NIDS), Steno (PCAP) & Zeek ([Docs](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/BPF))
- Updated Domain Stats & Frequency Server containers to Python3 & created new Salt states for them
- Added so-status script which gives an easy to read look at container status
- Added new in-house auth method [Security Onion Auth](https://github.com/Security-Onion-Solutions/securityonion-auth)
- Manage threshold.conf for Suricata using the thresholding pillar
- The ISO now includes all the docker containers for faster install speeds.
- You now set the password for the onion account during the iso install. This account is temporary and will be removed after so-setup. 
- Updated Helix parsers for better compatibility.
- Updated telegraf docker to include curl and jq.
- CVE-2020-0601 Zeek Detection Script. 



## Hybrid Hunter Alpha 1.1.3

### Changes:

- Overhaul of the setup script to support both ISO and network based setups.
- ISO will now boot properly from a USB stick.
- Python 3 is now default.
- Fix Filebeat from restarting every check in due to x509 refresh issue. 
- Cortex installed and integrated with TheHive. 
- Switched to using vanilla Kolide Fleet and upgraded to latest version (2.4) .  
- Playbook changes:
  - Now preloaded with Plays generated from Sysmon Sigma signatures in the [Sigma community repo](https://github.com/Neo23x0/sigma/tree/master/rules/windows/sysmon).  
  - New update script that updates / pulls in new Sigma signatures from the community repo .
  - Bulk enable / disable plays from the webui . 
  - Updated sigmac mapping template & configuration (backend is now `elastalert`) . 
  - Updated TheHive alerts formatting . 
- OS patch scheduling:
  - During setup, choose between auto, manual, or scheduled OS patch interval
  - For scheduled, create a new or import an existing named schedule


## Hybrid Hunter Alpha 1.1.2

### Changes:

- Quick firewall fix to address latest docker version.
- Added the option to install playbook from the initial install.
- Fixed an issue with multiple monitor interfaces not working properly.

## Hybrid Hunter Alpha 1.1.1

### Changes:

- Alpha 2 is here!
- Suricata 4.1.5.  
- Bro/Zeek 2.6.4.  
- TheHive 3.4.0 (Includes ES 6.8.3 for TheHive only).
- Fixed Bro/Zeek packet loss calculation for Grafana.
- Updated to latest Sensoroni which includes websockets support for job status updates without having to refresh the page.
- NIDS and HIDS dashboard updates.
- Playbook and ATT&CK Navigator features are now included.
- Filebeat now logs to a file, instead of stdout.
- Elastalert has been updated to use Python 3 and allow for use of custom alerters.  
- Moved Bro/Zeek log parsing from Logstash to Elasticsearch Ingest for higher performance and lower memory usage!
- Several changes to the setup script have been made to improve stability of the setup process:  
  - Setup now modifies your hosts file so that the install works better in environments without DNS.  
  - You are now prompted for setting a password for the socore user.  
  - The install now forces a reboot at the end of the install. This fixes an issue with some of the Docker containers being in the wrong state from a manual reboot. Manual reboots are fine after the initial reboot.

## Hybrid Hunter Alpha 1.1.0

### Changes:
- Alpha is here!! Check out the [[Hybrid Hunter Quick Start Guide|Hybrid-Hunter-Quick-Start-Guide]].
- There is a new PCAP interface called [Sensoroni](https://github.com/sensoroni/sensoroni). Pivoting is done via Kibana. See details [[here|Pulling-PCAP]]. 
- Bond interface setup now uses `nmcli` for better compatibility in the network based setup script.
- Filebeat traffic for HH components now use a separate port (5644). This will allow you to send Beats to the default port (5044) and choose how you want to secure it. It is still recommended to use full SSL via Filebeat and if you already have this set up you will need to change to port 5044. We will continue to refine this in future versions.
- Authentication is now enabled by default for all the web based components. There will be some major changes before we get to beta with how authentication in general is handled due to Elastic "Features" and other components.
- Add users to the web interface via `so-user-add` and follow the prompts.
- `so-allow` now exists to make your life easier.
- Bro 2.6.2.
- All Docker images were updated to reflect Alpha status.
- Disabled DEBUG logging on a lot of components to reduce space usage.
- Added a rule update cron job so the master pulls new rules down every day at 7AM UTC.
- You can now manually run a rule update using the `so-rule-update` command.

## Hybrid Hunter 1.0.8

### Changes:
- Suricata 4.1.4
- Eval and Master installs now ask which components you would like to install
- Fleet (osquery) now has it's own additional setup script
- Fleet setup script now generates auto install packages for Windows, CentOS, and Ubuntu
- When Fleet setup is completed, all SO nodes will auto install the appropriate auto install package
- We now have a progress bar during install!
- The setup script will now tell you if it was successful
- Added Grafana plugin Pie Chart
- The Hive Docker moved to Centos 7 based container


## Hybrid Hunter 1.0.7 

### Changes:
- Suricata 4.1.3
- Updated Influxdb to 1.7.5
- Updated Telegraf to 1.10.1
- Grafana is now 6.0.2
- Added support for TheHive!!! See the docs -> 
- You are now forced to select interfaces during setup. If you skipped this test the install was not happy [#26](https://github.com/Security-Onion-Solutions/securityonion-saltstack/issues/26)
- Reduced the RAM usage for ES in Eval mode [#25](https://github.com/Security-Onion-Solutions/securityonion-saltstack/issues/26)
- Eval Mode setup is now choose your own adventure style
- Fresh dockers for all the things to bring everything to 1.0.7
- New utility docker called SOctopus
- New html landing page now in dark mode


### Notes:
- Attempting to send a Bro event to The Hive that does not contain a source and destination IP (ex. Bro files, or X509) will result in an exception - a fix for this will be implemented in the next release.
- If attempting to pivot from Kibana, ensure that you can resolve the master via DNS -- otherwise, populate your local hosts file with an entry to point to the master.

## Hybrid Hunter 1.0.6 

### Changes:
- Updated Elastic Stack Components to 6.5.2
- Fixed an issue that was causing custom dashboards not to load.
- Fixed a salt race condition that would fail applying firewall rules resulting in the install to fail. Detail found [here.](https://github.com/Security-Onion-Solutions/securityonion-saltstack/issues/16)
- Added additional wait time when starting the Kibana docker so it can fully initialize before applying dashboards. This only applies on first install or when you add a new custom dashboard to salt.
- Suricata updated to 4.1.2
- Zeek updates:
  - Updated version to 2.6.1. The last "Bro" version.
  - Removed proxy calculation code from salt because this is no longer needed.
  - Now using logger to write the log files.
  - Added HASSH support.
- Removed firewall rules for analyst that are no longer needed now that NGINX proxies the connections.
- Updated to the latest Fleet version to 2.0.2. 
- Fully integrated Fleet support. You can now pivot by clicking LiveQuery in Kibana to the fleet interface to interact directly with hosts. [Follow this guide to set it up.](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Configuring-Osquery-with-Security-Onion)
- Added Osquery rule packs from Palantir. Their repo is [here.](https://github.com/palantir/osquery-configuration)

### Notes:
- If upgrading from 1.0.5 you will need to remove the local.bro from the exclude list text file. There are changes to bro to load hassh.
- The Palantir rule packs are not enabled by default. You will need to add hosts to this inside of Fleet.
- Current dashboards for Osquery data are extremely basic. Look for these to get better over time. Better yet please submit your dashboards and its possible that it will wind up in the distro!


## Hybrid Hunter 1.0.5 

### Changes:
- Access to web components is now done through port 443.
- CentOS will now use the local docker registry.
- Curator should trim the ES indexes on storage nodes.
- Elastalert should now be configured to read rules from `/opt/so/rules/elastalert` and log to `/opt/so/log/elastalert` for master nodes and Eval Mode.
- Eval Mode now uses Filebeat instead of a file input for sending logs to Logstash.
- Fleet installation for Master role to manage OSQuery endpoints through API port 8080.
- General Salt state module cleanup.
- MySQL container for Fleet and roadmap items (e.g. user auth, potential alert data, etc).
- Nginx proxying based on app name (e.g. `/kibana`, `/grafana`,`/fleet`).
- NIDS Alert search adjusted to query new `ids` event_type.
- Re-Install process completely reworked.
- Wazuh manager and agent installed to provide host-based monitoring for all roles.

### Notes:
- In 1.0.5 you can now re-install over top of an existing install and fully retain the data in ES, MySQL, Fleet etc. Do not delete the /opt/so on the master before a re-install or you will lose access to fleet and mysql. It will also retain the current SSL certificates. This is important because once you deploy osquery agents they are locked to the original cert. 
- The TLS server certificate presented when adding a new host in Fleet is actually the Nginx proxy certificate and will not allow certificate validation from osquery endpoints (Launcher will work using the `--insecure` flag). The Fleet certificate that should be distributed is located here: `/etc/pki/fleet.crt`.

## Hybrid Hunter 1.0.4 

### Changes:
- Checkins every 15 minutes are now working.
- Fixed an issue with storage nodes only using 1 pipeline worker. You should see a performance boost on dedicated storage nodes.
- Grafana, InfluxDB, Telegraf. Monitor all the things! See the docs [here](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Grafana).
- Improved Parsing. All Suricata data should now be parsing correctly.
- Bro now uses JSON to send logs.
- Setting the MTU for a sensor in advanced install will now actually set the MTU.
- You can now re-run setup and re-configure a device. [Details](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Upgrade-Script)
- Advanced setup option for master setup.
- Ability to change which bro logs you want sent in during advanced master install.
- Move PCAP tmp directory under /nsm.
- Create PCAP out directory for pulling pcaps. This is in preparation for the API coming in a later version.


### Notes:
- Due to a lot of changes in the pillars you will need to sync the repo and re-run setup on all existing HH nodes. All of your ES data etc should remain the same. 
- Scheduling is now working properly in salt. This means if you stop a required service it will automatically restart when it checks in again within 15 minutes. This won't fix an issue with why a service is crashing but will restart it. 


## Hybrid Hunter 1.0.3

### Changes:
- Suricata 4.1.0!
- You can now choose Suricata as a meta data source instead of Zeek/Bro - See Notes.
- Suricata will now restart automatically when changes are made to suricata.yaml or the rules.
- Custom logstash parsers will auto load on restart if you drop them in the proper custom directory.
- Logstash will restart if you make changes to the configs.
- Elastic Components are now 6.4.2.
- All dockers install from our official HH repo.
- Filebeat will now restart if changes are made to filebeat.yml.
- Zeek/Bro will now restart when changes are made to local.bro, node.cfg, or any policy.
- so-core docker will restart automatically when changes are made to nginx.conf
- Basic upgrade script. See the docs [here](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Upgrade-Script)
- Change install temp directory to a more secure location.
- Delete the salt key so you can re-install. 
- Reduce the verbosity of some install components.
- Fix a bug in eval mode with Stenographer not setting the proper interface. Thanks Dustin Lee!

### Known issues:
- NIDS dashboard display is limited to count and over time. This will continue to improve in follow up releases.
- If you are doing an eval install and don't have DNS on your network make sure you add the external IP and the hostname of the box to the hosts file. 

### Notes:
- Suricata Meta Data support adds the ability to use Suricata instead of Zeek/Bro for gathering meta data. Don't expect much to work in this first version as far as parsing or dashboards. We will continue to reel this in as we go forward. If you choose Suricata it will still prompt you for bro pins/processes.

## Hybrid Hunter 1.0.2

### Changes:
- Correct parsing of Suricata events. Thanks Wes Lambert!
- Turned off some extra Suricata logging that was redundant.
- eve.json should rotate now.
- Changed Logstash docker container to new naming convention in the sls.
- New Logstash docker that includes the new parser.

### Notes:
You will need to re-install your VMs for this update. Upgrade script is planned for 1.0.3

## Hybrid Hunter 1.0.1

### Changes:
- Full CentOS 7 support.
- **Evaluation Mode is now here!** You can now install everything on a single VM.
- General setup script cleanup and formatting to improve readability.
- Cancel should work more reliably during setup.
- Changed the name from "Technology Preview" to "Hybrid Hunter"

### Known issues:
- The checkin gets a single failure from a group conflict on CentOS. This is ok.
- The Device/Sensor count does not reflect the correct value in eval mode. 
- [Proxy settings get applied before you are prompted if you would like to make changes.](https://github.com/TOoSmOotH/securityonion-saltstack/issues/38)
- Setup script has a lot of verbosity. 

 
## Hybrid Hunter 1.0.0

### General differences

- All services run in their own docker containers.
- Support for Ubuntu 16.04 and CentOS 7.
- Removed the need for any GUI components.
- All management of Sensors is now centralized.
- No longer utilize AutoSSH for communication. Replaced with SSL.

### What hasn't been added yet?

- Sensors will "self heal" every 15 minutes.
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
- Community Bro runs in a docker container.
- Community Bro uses AF_Packet for packet acquisition. 

### Logstash

- Default policies are now contained inside the docker container.
- Filebeat and SSL are used to get events from sensors.