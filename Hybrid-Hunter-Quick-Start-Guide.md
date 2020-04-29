This is a quick start guide to getting your Hybrid Hunter installation configured with all components once you complete the install. 

### Adjust firewall rules using so-allow

All firewall rules for the entire deployment are managed on the master.  You will want to allow your own IP address (or range) to access Hybrid Hunter as an analyst. Run the command below and select the analyst role:    
  
`sudo so-allow`  

[[images/so_allow.png|alt=so_allow]] 

This process can take up to a minute if a highstate on the master is already running. 

### Security Onion Console

Once `so-allow` has completed, you should be able to open your browser and connect to Security Onion Console on your Hybrid Hunter installation.  Login using the email address and corresponding password you specified in the installer.  The Security Onion Console allows you to manage user accounts and also provides links to separate web interfaces like Kibana, Grafana, TheHive, and others.

### Grafana

Username: `admin`  
Password: `augusta`

### TheHive

Log into TheHive and add a user or change the admin account https://MASTERSERVER/thehive:  
  
Username: `hiveadmin`  
Password: `hivechangeme`

### Configure Osquery
Make sure you have DNS for this. You can use IP but we would highly recommend DNS.

Allow the range of your endpoints:  
`sudo so-allow` 

Run the osquery setup. This will create the packages needed for installing your agents as well as create the admin user for use with Fleet:  

`sudo so-fleet-setup admin@myorg.com`

It is recommended that you change this password inside the Fleet interface.

Refer to the [osquery documentation](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Osquery-with-Security-Onion) for further details.

### Playbook

If you enabled Playbook during setup, you can now access it by navigating to: https://MASTERSERVER/playbook and login with the following credentials:

Username: `analyst`   
Password: `changeme`

Refer to the [Playbook documentation](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Playbook) for further details.