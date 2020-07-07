**NOTE! The information below has been copied to https://securityonion.readthedocs.io/en/2.0/hive.html.**

New with HH 1.0.7 is the ability to install [TheHive](https://thehive-project.org/). TheHive is an incident response platform that you can escalate events from Kibana to work cases. This is a powerful tool that we will continue to experiment with to bring the best experience to Security Onion.

To activate TheHive, run the following command on your master after your normal install of HH:

`sudo salt-call state.apply hive`

Next connect to your https://YOURMASTER and select TheHive link. Log in with the default credentials and change your password for the admin account:

Username: `hiveadmin`  
Password: `hivechangeme`

In Kibana you can add events by clicking on the scripted field. This will use the API to add this new event.

[[images/kibana_hive.png|alt=Pivot]]  
