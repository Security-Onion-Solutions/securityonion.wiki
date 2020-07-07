**NOTE! The information has been copied to https://github.com/Security-Onion-Solutions/securityonion/issues/871**

### BPF Functionality
Responsible:

_Notes: Test on both Ubuntu network install & Centos ISO_
- [ ] Edit /opt/so/salt/pillar/static.sls with the values from [these](https://github.com/Security-Onion-Solutions/securityonion-saltstack/wiki/BPF#pillar-bpf-syntax) docs; Highstate the system and confirm no errors.
- [ ] Edit /opt/so/salt/pillar/minions/<hostname>.sls with different values; Highstate the system confirm that the bpf was overridden and applied successfully.

***

### Network Datasets - Basic Functionality
Responsible: 

_Notes:_ 

#### EVAL Install:
- [ ] Run `so-tcpreplay` & confirm traffic is replayed to `bond0`
- [ ] Login to Kibana & confirm that Zeek data has been generated and is viewable
- [ ] Login to TheHive & confirm that NIDS alerts have been generated and that you can pivot to the NIDS Dashboard
- [ ] View a network event in Kibana:
   - [ ] Pivot to the Indicator dashboard
   - [ ] Pivot to a Sensoroni transcript
   - [ ] Use the `Add2Hive` link to create a TheHive alert from the event

#### Distributed Install (Master + Forward):

***

### Playbook

Responsible:

_Notes: Login as analyst_

- [ ] Load sample play in Sigma Editor
- [ ] Click `Convert` & confirm the corresponding elasticsearch query appears in the righthand box
- [ ] Click `Create Play` and confirm that a Play is created