This is a quick start guide to getting your HH configured with all components once you complete the install.

After the install is complete:

Allow the analyst for your IP or range.  
`sudo so-allow`

Add a user for auth to the web UI etc.  
`sudo so-user-add <username>`

Configure Osquery
Make sure you have DNS for this. You can use IP but I would highly recommend DNS.
Allow the range of your endpoints:  
`sudo so-allow` 

Run the Osquery setup  
`sudo sh /opt/so/conf/fleet/so-fleet-setup.sh <MASTER DNS NAME> admin@myorg.com`

It will give you a password to log in with. It is recommended that you change this password inside the Fleet interface.

Log into the hive:  
`hiveadmin`
`hivechangeme`

