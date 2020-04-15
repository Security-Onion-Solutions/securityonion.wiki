This is a quick start guide to getting your HH configured with all components once you complete the install. 

**After the install is complete:**

Allow the analyst for your IP or range. This process can take up to a minute if a highstate on the master is already running. All firewall rules for the entire deployment are managed on the master. Run the command below and select the analyst role:    
  
`sudo so-allow`  

[[images/so_allow.png|alt=so_allow]] 

Once `so-allow` has completed, you should be able to open your browser and connect to your Hybrid Hunter installation.  Once you reach the main web page, you will see some links across the top.  Some of these components have their own authentication and you can find their default creds below.  For others like Kibana and Sensoroni, we have a new auth component.  The first time you try to authenticate, it will prompt you to create a new account.  Create the new account and then login with that new account.  You can also click `Create New User` in the top left of the main page.

### Grafana

Username: `admin`  
Password: `augusta`

### Configure Osquery
Make sure you have DNS for this. You can use IP but we would highly recommend DNS.

Allow the range of your endpoints:  
`sudo so-allow` 

Run the osquery setup. This will create the packages needed for installing your agents as well as create the admin user for use with Fleet:  

`sudo so-fleet-setup admin@myorg.com`

It is recommended that you change this password inside the Fleet interface.

Refer to the [osquery documentation](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Osquery-with-Security-Onion) for further details.

### TheHive

Log into TheHive and add a user or change the admin account https://MASTERSERVER/thehive:  
  
Username: `hiveadmin`  
Password: `hivechangeme`

### Playbook

If you enabled Playbook during setup, you can now access it by navigating to: https://MASTERSERVER/playbook and login with the following credentials:

Username: `analyst`   
Password: `changeme`

Refer to the [Playbook documentation](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Playbook) for further details.