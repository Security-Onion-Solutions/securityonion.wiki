The following documentation will guide you on how to configure the Security Onion components for OSQuery. There are a few steps that are needed in order to get this up and running. 

[[images/setuposq.png|alt=setup]]  
[[images/orgdeets.png|alt=org]]  
[[images/webaddress.png|alt=webaddress]]  


sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.2.0/24
sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh osquery_endpoint 192.168.0.0/16