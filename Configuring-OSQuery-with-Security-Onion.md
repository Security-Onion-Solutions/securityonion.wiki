The following documentation will guide you on how to configure the Security Onion components for OSQuery. There are a few steps that are needed in order to get this up and running. 

Enable access from your host to the master: 
   
`sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.54.20` 

Once you have enabled the access connect to your server from a browser to:  
  
`http://server/fleet/setup`

Follow the wizard and enter in the required information:  
  
  
[[images/setuposq.png|alt=setup]]  
[[images/orgdeets.png|alt=org]]  
[[images/webaddress.png|alt=webaddress]]  


sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh osquery_endpoint 192.168.0.0/16