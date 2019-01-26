
### Q. How do I allow access to my Kibana instance running on the master?  
A. To allow access on the master to hit Kibana run one of the following commands:  

For a single host:
```
sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.30.1
```
For a network range:
```
sudo /opt/so/saltstack/pillar/firewall/addfirewall.sh analyst 192.168.30.0/24
```

### Q. How do I restart filebeat on a sensor?  
A. Run the following commands:  

```
sudo docker stop so-filebeat && sudo salt-call state.apply filebeat
```

### Q. I get the following error: Rendering SLS 'base:ssl' failed: Jinja variable 'dict object' has no attribute u'mymaster'
A. This can be caused by a couple of things. This occurs most commonly when the case of the hostname doesn't match. For example, if your master hostname is MasterHostname and you enter masterhostname on a minion during setup the certificate will fail. You must match the case. The other issue is there was something wrong with the CA state. Try running:
```
sudo salt-call state.apply ca
```

### Q. How do I access the PCAP?

A. See the following article on [Pulling PCAP](Pulling-PCAP)

### Q. How do I access Grafana?

A. See the following article on [Grafana](Grafana)