# HH Osquery - Client Deployment & Kibana Dashboards

 ### Prerequisites
 -Fleet initial setup complete (see [here](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/Configuring-OSQuery-with-Security-Onion))
 
 -HH osquery configuration loaded  (`fleetctl apply -f osquery.conf`, [osquery.conf](https://gist.github.com/defensivedepth/9fefa4bda5945ff554243cad7eac9722))   



### Osquery Deployment 

To deploy osquery, you will need to use the following information:


Fleet Host IP -   
		$HostIP:8080


Fleet enroll secret -   
   Can be found in the Fleet Web UI or by using fleetctl (`fleetctl get enroll-secret`)
        
Fleet certificate -   
	Do not use the one in the Fleet UI - instead, use the cert here: `/etc/pki/fleet.crt`

        
Use the following flag file as a starting point: [osquery.flags](https://gist.github.com/defensivedepth/161c62677334c3118163881e055d9caf)


### Osquery data in Kibana

All osquery logs can be found by using the following query:  `event_type: osquery`

There are also two osquery dashboards. You will have to search for them, as they are not currently linked in the main navigation panel.


##### Dashboard: Osquery - Overview

This dashboard gives an overview of the osquery logs. It should work out of the box no matter how you schedule or name your queries & packs as long as the osquery configuration (from the prereq) is used.


##### Dashboard: Osquery - Chrome Extensions

This dashboard gives an idea of how to visualize osquery data - in this example, Chrome Extensions. For this dashboard to work the following query should be scheduled (it's a bit longer because it filters out common benign Chrome extensions). Also, the query name should include the word `chrome` somewhere in it.


`SELECT users.username,chrome_extensions.*,chrome_extensions.path FROM users CROSS JOIN chrome_extensions USING (uid) where identifier not in ('aapocclcgogkmnckokdopfmhonfmgoek','aohghmighlieiainnegkcijnfilokake', 'apdfllckaahabafndbhieahigkjlhalf','felcaaldnbdncclmgdcncolpebgiejap','pjkljhegncpnkpknbcohdijeoejaedia','pkedcjkdefgpdelpbcmbmeomcjbeemfm','blpcfgokakmgnkcojhhkbfbldkacnbeo','ghbmnnjooekpmoecnnnilnnbdlolhkhi','nmmhkkegccagdldgiimedpiccmgmieda');`