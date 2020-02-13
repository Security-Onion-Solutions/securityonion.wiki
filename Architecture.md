The main design philosophy of Hybrid Hunter is to enable a modular and flexible architecture allowing you to dedicate resources to specific functions depending on your performance needs. 

### Forward Node  
A forward node consists of all the sensor components to monitor the network. Currently these are the services that are run on each sensor:
- Suricata
- Zeek or Community NSM
- Google Stenographer
- Filebeat

### Search Node (formerly known as Storage Node)
- Logstash for Parsing and Indexing
- Elastic Search
  
### Master Node  
- REDIS
- Logstash
- Kibana

### Parsing Node  
### Warm Node  
### Hot Node  


 