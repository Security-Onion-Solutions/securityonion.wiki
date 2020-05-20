# Hybrid Hunter Beta ISO

The current ISO image installs a base install of CentOS 7 and still requires internet access to download the proper docker containers. Here is a list of advantages of installing via ISO:

- All CentOS 7 updates as of May 2020.
- Includes Docker, Salt, and Wazuh reducing overall install time.
- All docker containers are now in the image to reduce the need to pull them from the internet.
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

## Version 1.2.2 Beta 1 ISO Download

[HH1.3.0-121.ISO](https://download.securityonion.net/file/Hybrid-Hunter/HH-1.3.0-121.iso)  

MD5: 755A535B869488B8C5C72AD43FCD2598  
SHA1: 42B4C828ADD9762A03F7DD6CA37F6FD2CEBB4EF6  
SHA256: C1B57C26627180EB703D16F7C6A4A03A7D69343335AA81A106E15987BDEF4E9B


## Instructions
* Download the ISO image and verify using one or more of the checksums above.
* Boot the ISO in a machine that meets the minimum hardware specs listed above.
* Follow the prompts to complete the installation and reboot.  
* Login using the user `onion` and the password you set.
* Follow the prompts to configure your system.
* Proceed to the [Quick Start Guide](Hybrid-Hunter-Quick-Start-Guide).