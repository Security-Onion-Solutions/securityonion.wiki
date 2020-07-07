**NOTE! The information below has been copied to https://securityonion.readthedocs.io/en/2.0/wazuh.html.**

Security Onion utilizes [Wazuh](https://wazuh.com/) as a native HIDS (host-based intrusion detection system) on each of the Security Onion nodes.

The Wazuh components include:

`manager` - runs inside of `so-wazuh` Docker container; performs overall management of agents

`API`  - runs inside of `so-wazuh` Docker container; allows for remote management of agents, querying, etc.

`agent` - runs directly on each host; monitors logs/activity and reports to `manager`

The Wazuh API runs at TCP port `55000` locally, and currently uses the default credentials of `user:foo` and `password:bar` for authentication.  Keep in mind, the API port is not exposed externally by default.  Therefore, firewall rules need to be in place to reach the API from another location other than the Security Onion node on which the targeted Wazuh manager is running.