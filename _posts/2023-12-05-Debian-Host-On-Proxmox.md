---
title: Building a Debian host on Proxmox
date: 2023-12-05
categories: [Homelab, Proxmox]
tags: [homelab, proxmox, linux, debian]     # TAG names should always be lowercase
image:
   path: ../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/Installed_Applications.webp
---

1. A running [Proxmox](https://www.proxmox.com/en/downloads) install, see my [Proxmox-Build](https://thebloody.cloud/posts/Cheap-Home-Proxmox-Server/)

2. A downloaded debian net install from the debian site [from this link](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/).

Select the following when running through the startup wizard.

## General

| **General** |                            |               |                      |
| :---------- | :------------------------- | :------------ | :------------------- |
| Node:       | (dependents on setup)      | Resource Pool | (dependent on setup) |
| VM ID:      | (take default or pick one) |               |                      |
| Machine:    | Debian-Server-Prod-1       |               |                      |

| **OS**                           |                                 |          |                  |
|:---------------------------------| :------------------------------ | :------- | :--------------- |
| Use CD/DVD disc image file (iso) |                                 | Guest OS |                  |
| Storage:                         | (where you saved your ISO)      | Type     | Linux            |
| ISO Image:                       | debian-12.1.0-amd64-netinst.iso | Version  | 6.x - 2.6 Kernel |

For the best performance, I tend to keep *EFI Storage* and the *Disk Storage* on the local NVME drive of my proxmox server. This is of course dependent on your setup, I always have a sceduled backup for all my VM's to my [TrueNAS](https://www.truenas.com/) server.

| **System**       |                        |                  |                    |
| :--------------- | :--------------------- | :--------------- | :----------------- |
| Graphics Card:   | Default                | SCSI Controller: | VirtIO SCSI single |
| Machine:         | q35                    | Qemu Agent:      | ticked             |
| Firmware         |                        |                  |                    |
| BIOS:            | OVMF (UEFI)            | Add TPM:         | Unticked           |
| Add EFI Disk:    | Ticked                 |                  |                    |
| EFI Storage:     | local-storage          |                  |                    |
| Pre-Enroll keys: | Ticked                 |                  |                    |

| **Disks**        |                           |            |                    |
| :--------------- | :------------------------ | :--------- | :----------------- |
| Bus/Device:      | SCSI                      | Cache:     | Default (No Cache) |
| SCSI Controller: | VirtIO SCSI Single        | Discard:   | Default unticked   |
| Storage:         | local-storage             | IO thread: | Ticket             |
| Disk Size (GiB): | 32 (This is up to you)    |            |                    |
| Format:          | QEMU image format (qcow2) |            |                    |

| **CPU** |    |              |               |
| :------ | :- | :----------- | :------------ |
| Socket: | 1  | Type:        | x86-64-v2-AES |
| Cores:  | 2  | Total cores: | 2             |

| **Memory**    |                           |
| :------------ | :------------------------ |
| Memory (MiB): | 2048 (Workload Dependent) |

| **Network** |                                   |              |                          |
| ----------- | --------------------------------- |-----------|--|--------------------------|
| Bridge:     | vrbr1 (Yours may be different)    | Model:       | VirtIO (paravirtualized) |
| VLAN Tag:   | no VLAN (dependent on your setup) | MAC Address: | auto                     |
| Firewall:   | Ticked                            |              |                          |

Run through the installation until you get to this screen. Just press the continue button and continue, this will install the sudo package and add next account to that group.

![Root Password](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/Root_Password.webp)

With regards to server installations, these are the ones that I would normally choose as a base installation.

![Pick applications](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/Installed_Applications.webp)

## Install and setup Automatic Updates

The purpose of unattended-upgrades is to keep the computer current with the latest security (and other) updates automatically. If you plan to use it, you should have some means to monitor your systems, such as installing the apt-listchanges package and configuring it to send you emails about updates.

Install by running the following command.

```bash
sudo apt install -y unattended-upgrades apt-listchanges
```

Setup and enable automatic upgrades.

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

![Automatic Updates](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/unattended-upgrades.webp)

If you change something, be sure to test it, you can do this with the following command.

```bash
sudo unattended-upgrades --dry-run --debug
```

## Optional Configuration

If you need to make changes to the configuration file. The default configuration file can be found here at */etc/apt/apt.conf.d/50unattendd-upgrades*. Open it with the text editor of your choice (for me it's nano).

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

### Clean-up Unused Packages

Prevent /boot and disk space from filling up with old kernel versions and orphaned dependencies

   ```bash
   Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
   Unattended-Upgrade::Remove-Unused-Dependencies "true";
   ```

### Deleting Unused Dependencies

You can explicitly set up the unattended-upgrades service to remove unused dependencies by changing the *Remove-Unused-Kernel-Packages*, *Remove-New-Unused-Dependencies* and *Remove-Unused-Dependencies* option to true. Remember to remove **//** to uncomment these lines.

```bash
// Remove unused automatically installed kernel-related packages
// (kernel images, kernel headers and kernel version locked tools).
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";

// Do automatic removal of newly unused dependencies after the upgrade
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";

// Do automatic removal of unused packages after the upgrade
// (equivalent to apt-get autoremove)
Unattended-Upgrade::Remove-Unused-Dependencies "true";
```

### Automatic Reboots

If you want your server to automatically reboot when a kernel or critical system update requires it, schedule it for a low-traffic hour rather than letting it happen immediately
  
```bash
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```

### Install and setup UFW firewall

1. Install UFW (Uncomplicated FireWall) on your Debian system.

   ```bash
   sudo apt install ufw
   ```

   ![Install UFW](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/Install_UFW.webp)

2. Enable IPv6 support in ufw

   I don't use IPv6 at my work or in my homelab, but at some point I might, so I see no downside to enabling IPv6 just now. It will probably save me some troubleshooting issues further down the line. I think that this might be especially handy if I intend to use these instructions on a cloud Linux instance.

   ```bash
   sudo nano /etc/default/ufw
   ```

      ![Edit UFW IPv6](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/UFW_IPv6.webp)

   Ensure that IPv6 is enabled.

   ![IPv6 enabled](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/UFW_Config.webp)

      Allow ssh prior to enabling the firewall (just in case it's in the cloud, you don't want to lock yourself out)

   ```bash
   sudo ufw allow ssh
   ```

   Start and enable ufw on boot.

   ```bash
   sudo ufw enable
   ```

   ```bash
   sudo ufw status
   ```

   ![UFW Status](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/Status.webp)

### Install Docker (Optional)

1. Add Docker's official GPG key

   ```bash
   sudo apt-get update
   sudo apt-get install ca-certificates curl gnupg
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   ```

2. Add the repository to Apt sources

   ```bash
   echo \
     "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
     "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
     sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt-get update
   ```

3. To install the latest version, run

   ```bash
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

4. Verify that the installation is successful by running the hello-world image.

   ```bash
    sudo docker run hello-world
   ```

5. The output that you should get.
![Hello World](../assets/img/posts/2023/2023-12-05-Debian-Host-On-Proxmox/hello_world.webp)

6. Running docker as a non root user (add a user to the docker group). After running the command, you will have to log off and on for the groups new membership to be applied

   ``` bash
   sudo usermod -a -G docker $USER
   ```

   At this point you should be able to run docker commands withough the sudo pre-requisite.

   ``` bash
   docker run hello-world
   ```

## References

* KVM QUEMM virtual machine [types](https://pve.proxmox.com/wiki/Qemu/KVM_Virtual_Machines)
* Akamai - [Automating Security Updated](https://www.linode.com/docs/guides/how-to-configure-automated-security-updates-debian/)
* Debian Wiki - [Automatic Updates](https://wiki.debian.org/UnattendedUpgrades#:~:text=The%20purpose%20of%20unattended%2Dupgrades,send%20you%20emails%20about%20updates.)
* Digital Ocean - How To Setup a Firewall with UFW on an [Ubuntu and Debian](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server) Cloud Server
* How to install UFW on [Debian 12](https://www.cyberciti.biz/faq/set-up-a-firewall-with-ufw-on-debian-12-linux/)
* How to install docker on [Debian 12](https://docs.docker.com/engine/install/debian/)
* Running the docker daemon as a [non root](https://docs.docker.com/engine/security/rootless/) user
