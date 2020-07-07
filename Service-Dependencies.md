**NOTE! The information below has been copied to https://securityonion.readthedocs.io/en/2.0/docker.html**

# Docker Dependencies

## TheHive / Cortex
* `so-thehive` - REQ - TheHive Web App
* `so-thehive-cortex` - OPT - Cortex Web App
* `so-thehive-es` - REQ - TheHive & Cortex state data

## Fleet
* `so-fleet` - REQ - Fleet Web App
* `so-mysql` - REQ - Fleet state data
* `so-redis` - REQ - Required for live querying

## Playbook
* `so-playbook` - REQ - Playbook Web App
* `so-navigator` - OPT - Navigator Web App
* `so-soctopus` - REQ - Automation

## SOCtopus
* `so-soctopus` - REQ - SOCtopus App
* `so-elasticsearch` - OPT - Automation

## Suricata
* `so-suricata` - REQ - Suricata app

## Kibana
* `so-kibana` - REQ - Kibana Web App
* `so-elasticsearch` - REQ - 

## Zeek
* `so-bro` - REQ - Zeek app