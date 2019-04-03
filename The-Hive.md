New with HH 1.0.7 is the ability to install [The Hive](https://thehive-project.org/). The Hive is an incident response platform that you can escalate events from Kibana to work cases. This is a powerful tool that we will continue to experiment with to bring the best experience to Security Onion.

To activate The Hive run the following command on your master after your normal install of HH:

`sudo salt-call state.apply hive`

Next connect to your https://YOURMASTER and select The Hive link. Log in with the default credentials and change your password for the admin account:

`username: hiveadmin`  
`password: hivechangeme`

In Kibana you can add events by clicking on the scripted field. This will use the API to add this new event.
 
[[images/TheHivePivot.png|alt=Pivot]]  