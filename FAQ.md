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

### Q. How do I restart filebeat on a sensor?  
A. Run the following commands:  

```
sudo docker stop so-filebeat && sudo salt-call state.apply filebeat
```