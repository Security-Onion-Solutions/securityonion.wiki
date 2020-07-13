**Please see our new documentation site at https://docs.securityonion.net/en/2.0/**

### Q. I don't have DNS name resolution in my environment. Will this cause problems with the installer?  
A. We utilize strict SSL to help keep HH secure and due to that we require name resolution. In order for the master install to work correctly without DNS make sure your `/etc/hosts` file looks like the following:

```
127.0.0.1   YOURHOSTNAME YOURHOSTNAME.localdomain localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```

It is imperative that YOURHOSTNAME.localdomain is included in this hosts entry for the install to complete properly. 


### Q. How do I allow access to my Kibana instance running on the master?  
A. To enable access on the master to Kibana, simply run the following command:  

```
sudo so-allow
```

### Q. How do I restart filebeat on a sensor?  
A. Run the following command:  

```
sudo so-filebeat-restart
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