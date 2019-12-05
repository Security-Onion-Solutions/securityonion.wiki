## Overview

Playbook is a web application that allows you to create Detection Playbooks, which itself consists of individual plays. These plays are self-contained and describe the different aspects around the particular detection strategy.

The key components of a play are: 

1) Objective & Context - what exactly are we trying to accomplish and why 

2) What are the follow-up actions required to validate when results are seen

3) The actual query needed to implement the play's objective. In our case, the ElastAlert / Elasticsearch configuration.

Any results from a Play will generate an Alert within TheHive.

The final piece to Playbook is automation. Once a Play is made `active`, the following happens:

-The required ElastAlert config is put into production  
-Case Template for TheHive is created  
-ATT&CK Navigator layer is updated to reflect current coverage  

## Logging in

You can access Playbook by navigating to: https://MASTER/playbook and login with the following credentials:

Username: `analyst`  
Password: `changeme`


## Creating a new Play

To create a new play, click on the `New Play` link in the upper right of the UI. Paste the Sigma signature into the `Sigma` field and then click `Create`. You will be redirected to the Playbook homepage and should see your newly created Play at the very top of the listing.

## Sigma Support

Sigma support currently extends to the following logsources in Security Onion:   
-osquery   
-network (via bro logs)   
-Windows Eventlogs (via Winlogbeat)