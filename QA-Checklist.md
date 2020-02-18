

### BPF Functionality
_Notes: Test on both Ubuntu network install & Centos ISO_
* Edit /opt/so/salt/pillar/static.sls with the values from [these](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/BPF#pillar-bpf-syntax) docs; Highstate the system and confirm no errors.
* Edit /opt/so/salt/pillar/minions/<hostname>.sls with different values; Highstate the system confirm that the bpf was overridden and applied successfully.

### Playbook
_Notes: Login as analyst_

* Load sample play in Sigma Editor
* Click `Convert` & confirm the corresponding elasticsearch query appears in the righthand box
* Click `Create Play` and confirm that a Play is created
* 
