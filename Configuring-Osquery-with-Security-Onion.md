The following documentation will guide you on how to configure the Security Onion components for OSQuery. There are a few steps that are needed in order to get this up and running. 

Enable access from your host to the master: 
   
`sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.54.20` 

Once you have enabled the access connect to your server from a browser to:  
  
`https://MASTERSERVER/fleet/setup`

Follow the wizard and enter in the required information:  
  
  
[[images/setuposq.png|alt=setup]]  
[[images/orgdeets.png|alt=org]]  
[[images/webaddress.png|alt=webaddress]]  

The certificate needed for clients to connect to the master is located on the master in /etc/pki/fleet.crt You will need to save this locally for use with distributing your clients. This guide does not cover client deployments. You can go [here for that.](Osquery-Client-Configuration)
  
Now we need to apply the security onion configuration:

`sudo docker exec -it so-fleet /bin/sh `  
  
Replace MASTERSERVER with the IP of the master:   
  

`fleetctl config set --address https://MASTERSERVER --tls-skip-verify && fleetctl login && sh /packs//hh/hh-post-login.sh `    
  
`exit `  

Allow access from your client networks so the clients can access the api:  
  
`sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh osquery_endpoint 192.168.0.0/16 `

Next step is to [configure your clients](Osquery-Client-Configuration).