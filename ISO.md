# Hybrid Hunter Alpha ISO

The current ISO image installs a base install of CentOS 7 and still requires internet access to download the proper docker containers. Here is a list of advantages of installing via ISO:

- All CentOS 7 updates as of December 9th 2019.
- Includes Docker, Salt, and Wazuh reducing overall install time.
- Will detect multiple drives and you can choose which one to assign as /nsm.
- The tmp directory is a dedicated partition and is mounted noexec.
- Local firewall only allows ssh connections until install is completed.
- Adds a banner to sshd that warns of unauthorized access.
- Forces the creation of an admin user and disables the default account.

## Requirements

Evaluation Mode:

- Minimum 12GB of RAM
- Minimum 4 CPU cores
- Minimum 2 NICs
- Minimum 100GB storage space

Distributed:

- Minimum 8GB of RAM per VM
- Minimum 4 CPU cores per VM
- Minimum 2 NICs for forward nodes
- Minimum 40GB storage space

## Version 1.1.3

[HH1.1.3-21.iso](https://github.com/Security-Onion-Solutions/securityonion-hh-iso/releases/download/HH1.1.3/HH-1.1.3-21.iso)  
MD5: 0FDACF6A2BB63B390C4D7FA46CCA3AA5  
SHA1: 20506D5C535CF5D0E2F7440C8ACBE9D318049B7D  
SHA256: EAEE7DC173F0E91BED43BDA13A84A20167975B5F7BD6598BE2D434AB29EAC51B


## Login Information
Username:
`onion`

Password:
`V@daL1aZ`

## Instructions
* Download the ISO image and verify using one or more of the checksums above.
* Boot the ISO in a machine that meets the minimum hardware specs listed above.
* Follow the prompts to complete the installation and reboot.  
* Login using the credentials above.
* Follow the prompts to configure your system.
* Proceed to the [Quick Start Guide](Hybrid-Hunter-Quick-Start-Guide).