**NOTE! The information below has been copied to https://securityonion.readthedocs.io/en/2.0/salt.html.**

Information about the new configuration layout

/opt/so/saltstack/pillar/static.sls

```
static:
  hnmaster: GLOBALHOMENET - This is your home_net for you grid. Can be overridden on each sensor.
  ntpserver: YOURNTPSERVER
  homenet: YOURHOMENET
  proxy: PROXYSERVER
  broversion: BRO|COMMUNITY
  masterupdate: 0|1
```
The static.sls configuration file houses global configuration settings for your entire grid. Most of these setting can be overridden in the sensorname.sls file.

/opt/so/saltstack/pillar/minions/sensorname.sls

```
sensor:
  interface: bond0
  mainip: IPADDRESS of the Sensor
  
``` 