### Osquery Deployment 

To deploy osquery, you will need to use the following information:


Fleet Host IP -   
		$MASTERSERVER:8080


Fleet enroll secret -   
   Can be found in the Fleet Web UI or by using fleetctl (`fleetctl get enroll-secret`)
        
Fleet certificate -   
	Do not use the one in the Fleet UI - instead, use the cert here: `/etc/pki/fleet.crt` on the master. You can use scp to copy it local. Or you can simply cat it and copy and paste it.

## Setting up Windows Agents  
1. Install [chocolatey.](https://chocolatey.org/)  
2. Install the Osquery package: `choco install osquery`
3. Follow this [guide](https://osquery.readthedocs.io/en/stable/installation/install-windows/) on getting the initial daemon up and running.  
4. Copy the fleet.crt to fleet.pem in the C:\ProgramData\osquery\certs directory.  
5. Create a plain text file called osq and put the enroll secret inside of it.
6. Create a flags file called C:\ProgramData\osquery\osquery.flags.default using the following example:  

--tls_hostname=devmastercentos:8080  
--tls_server_certs=C:\ProgramData\osquery\certs\fleet.pem
--host_identifier=uuid  
--enroll_tls_endpoint=/api/v1/osquery/enroll  
--config_plugin=tls  
--config_tls_endpoint=/api/v1/osquery/config  
--config_tls_refresh=10  
--disable_distributed=false  
--distributed_plugin=tls  
--distributed_interval=10  
--distributed_tls_max_attempts=3  
--distributed_tls_read_endpoint=/api/v1/osquery/distributed/read  
--distributed_tls_write_endpoint=/api/v1/osquery/distributed/write  
--logger_plugin=tls  
--logger_tls_endpoint=/api/v1/osquery/log  
--logger_tls_period=10  
--enroll_secret_path=C:\ProgramData\osquery\osq  
--logger_snapshot_event_type=true  

7. Start the service. The host should show up in the console within a few seconds.  
    

### Osquery data in Kibana

All osquery logs can be found by using the following query:  `event_type: osquery`


##### Dashboard: Osquery - Overview

This dashboard gives an overview of the osquery logs. It should work out of the box no matter how you schedule or name your queries & packs as long as the osquery configuration (from the prereq) is used.


##### Dashboard: Osquery - Chrome Extensions

This dashboard gives an idea of how to visualize osquery data - in this example, Chrome Extensions. This dashboard is not linked on the navigation page but can be found at https://MASTERSERVER/kibana/blah . For this dashboard to work the following query should be scheduled (it's a bit longer because it filters out common benign Chrome extensions). Also, the query name should include the word `chrome` somewhere in it.


`SELECT users.username,chrome_extensions.*,chrome_extensions.path FROM users CROSS JOIN chrome_extensions USING (uid) where identifier not in ('aapocclcgogkmnckokdopfmhonfmgoek','aohghmighlieiainnegkcijnfilokake', 'apdfllckaahabafndbhieahigkjlhalf','felcaaldnbdncclmgdcncolpebgiejap','pjkljhegncpnkpknbcohdijeoejaedia','pkedcjkdefgpdelpbcmbmeomcjbeemfm','blpcfgokakmgnkcojhhkbfbldkacnbeo','ghbmnnjooekpmoecnnnilnnbdlolhkhi','nmmhkkegccagdldgiimedpiccmgmieda');`