**Please see our new documentation at https://docs.securityonion.net/en/2.0/**

# Getting Started
To access Grafana, navigate to: `https://<masterserver>/grafana`.

Enter the following credentials:

Username: `admin`  
Password: `augusta`

If you want to change this password you can modify the following on the master:
```
/opt/so/saltstack/salt/common/init.sls line 379:

- environment:
  - GF_SECURITY_ADMIN_PASSWORD=augusta
```
## Modifying Dashboards
To modify the dashboards, you will need to duplicate them. We are looking for dashboards to include, so please post them to [/r/securityonion](https://www.reddit.com/r/securityonion).

  