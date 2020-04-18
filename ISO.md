# Hybrid Hunter Alpha ISO

The current ISO image installs a base install of CentOS 7 and still requires internet access to download the proper docker containers. Here is a list of advantages of installing via ISO:

- All CentOS 7 updates as of April 2020.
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

## Version 1.2.1 Beta 1 ISO Download

[HH1.2.1-6.ISO](https://download.securityonion.net/file/Hybrid-Hunter/HH-1.2.1-6.iso)  

MD5: D7E66CA8AAC37E70E2A2F7BB12EB3C23  
SHA1: D91D921896F9ADA600EBA0ADAA548D8630B5341F  
SHA256: D69E327597AB429DCE13C1177BCE6C1FAD934E78A09F73D14778C2CAE616557B  


## Instructions
* Download the ISO image and verify using one or more of the checksums above.
* Boot the ISO in a machine that meets the minimum hardware specs listed above.
* Follow the prompts to complete the installation and reboot.  
* Login using the user `onion` and the password you set.
* Follow the prompts to configure your system.
* Proceed to the [Quick Start Guide](Hybrid-Hunter-Quick-Start-Guide).