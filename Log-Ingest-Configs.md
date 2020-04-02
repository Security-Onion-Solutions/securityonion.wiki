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

WinLogbeat supported

### Master + Search
**Pipeline:** ? [Fleet | Forward] --> Logstash [M+S] --> ES Ingest [M+S]  
**Logs:** Zeek, Suricata, Wazuh, Osquery/Fleet

WinLogbeat supported

### Heavy
**Pipeline:** Filebeat [Heavy Node] --> Logstash [Heavy] --> ES Ingest [Heavy]
**Logs:** Zeek, Suricata, Wazuh, Osquery/Fleet

### Search
**Pipeline:** Redis [Search] --> Logstash [Search] --> ES Ingest [Search]
**Logs:** Zeek, Suricata, Wazuh, Osquery/Fleet

### Forward
**Pipeline:** Filebeat [Forward] --> Logstash [M | M+S] --> ES Ingest [S | M+S]  
**Logs:** Zeek, Suricata, Wazuh