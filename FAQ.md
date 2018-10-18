# FAQ

### Q. How do I allow access to my Kibana instance running on the master?  
A. To allow access on the master to hit Kibana run one of the following commands:  

For a single host:
```
/opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.30.1
```
For a network range:
```
/opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.30.0/24
```