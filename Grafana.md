# Getting Started
Starting in Hybrid Hunter v1.0.4 comprehensive monitoring of all the devices in your grid is now included. You can access the interface by connecting to your master on port 3000:

```
http://<masterserver>:3000
username: admin
password: augusta
```
This will eventually be behind the nginx proxy where we can leverage SSL and the authentication it will provide. If you want to change this password you can modify the following on the master:
```
/opt/so/saltstack/salt/common/init.sls line 379:

- environment:
  - GF_SECURITY_ADMIN_PASSWORD=augusta
```
## Modifying Dashboards
To modify the dashboards you will need to duplicate them. We are looking for dashboards to include so please posr them to [/r/securityonion](https://www.reddit.com/r/securityonion)

  