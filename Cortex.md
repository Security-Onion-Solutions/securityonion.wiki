**NOTE! The information below has been copied to https://securityonion.readthedocs.io/en/2.0/cortex.html.**

### Introduction
We use Cortex to provide additional context around data from Security Onion via TheHive.  Cortex allows us to perform additional actions on observables, like submit them for analysis, or perform response actions.

A more complete description of Cortex can be found here:

https://github.com/TheHive-Project/Cortex

In Security Onion: Hybrid Hunter, Cortex is set up with two default organizations:

`cortex` - This is a default organization that is created by Cortex for overall management.   
`SecurityOnion` - This is an organization that we create to enable analyzers by default and provide integration with TheHive.   

It is always recommended that you create your own organization, but the provided organizations should work for testing.

You can log in to Cortex with the default Cortex administrator account and password:

Username: `cortexadmin`  
Password: `cortexchangeme`

After logging in, change the password for the superadmin (`cortexadmin`) account, and configure a password for the `soadmin` account (`SecurityOnion` organization).

After specifying a password for the `soadmin` user, log in to Cortex with the same account.  You should then be able to configure additional analyzers or details, as needed.

**_Note that the `soadmin` user already has a random API key generated upon initial setup, and that is used for integration with TheHive and SOCtopus.  If you change this value, you must also change the value in `/opt/so/saltstack/pillar/static.sls` and re-run any applicable Salt states._**