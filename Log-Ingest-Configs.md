### Eval
**Pipeline:** Filebeat [EVAL Node] --> ES Ingest [EVAL Node]   
**Logs:** Zeek, Suricata, Wazuh, Osquery/Fleet

WinLogbeat?

### Fleet Standalone
**Pipeline:** Filebeat [Fleet Node] --> Logstash [M | M+S] --> ES Ingest [S | M+S]  
**Logs:** Osquery

### Master
**Pipeline:** ? [Fleet | Forward] --> Logstash [Master] --> ES Ingest [S]  
**Logs:** Zeek, Suricata, Wazuh, Osquery/Fleet

### Master + Search
**Pipeline:** ? [Fleet | Forward] --> Logstash [M+S] --> ES Ingest [M+S]  
**Logs:** Zeek, Suricata, Wazuh, Osquery/Fleet


### Heavy


### Search


### Forward
