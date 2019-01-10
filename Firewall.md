Managing firewall rules for all devices can be done from the master node. There are specific roles with firewall rules associated with each role. 

analyst.sls - This is a list of hosts and networks that are allowed the analyst role. 
- 80
- 443  
beats_endpoint.sls
- 5044  
forward_nodes.sls
- 5044  
- 6379     
masterfw  
minions.sls
- 4505   
- 4506  
- 8086  
osquery_endpoint.sls
- 8080  
storage_nodes.sls