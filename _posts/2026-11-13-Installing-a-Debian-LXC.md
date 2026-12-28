---
title: Installing and setting up a Home Debian LXC container on Proxmox
date: 2026-11-13
draft: false
categories: [Homelab, Docker, LXC]
tags: [homelab, docker, lxc]     # TAG names should always be lowercase
image: 
   path: ../assets/img/posts/headers/Tux_Linux.webp
---

The main reason I'm starting to move some of my Proxmox containers over to LXC containers, is to make better use of the resources I have in my home-lab (have you seen the price of memory!). I just can't justify the price of a hardware upgrade at the moment. Hopefully next year (when the AI bubble bursts), I’ll be able to afford an upgrade.

- **System Containers vs. Application Containers:** Proxmox LXC runs full Linux system distributions (like Ubuntu, Debian, or Alpine) rather than single-process application containers. With recent Proxmox releases, OCI (Open Container Initiative) image support is also available as a technology preview to convert application images into the LXC stack. \[[1](https://forum.proxmox.com/threads/proxmox-containers-vs-running-a-vm-and-using-docker.123987/), [2](https://www.horizoniq.com/blog/proxmox-lxc/), [3](https://pve.proxmox.com/wiki/Linux_Container)\]
- **Resource Efficiency:** LXC boots in seconds and uses significantly less CPU and RAM overhead than full KVM/QEMU virtual machines. \[[1](https://www.youtube.com/watch?v=qGgq5Sp1BWc&t=9), [2](https://www.horizoniq.com/blog/proxmox-lxc/)\]
- **Kernel Sharing:** Because they share the host kernel instead of running an independent one, they offer high performance but cannot run non-Linux operating systems or perform live migration across nodes the way full VMs can. \[[1](https://www.naturalborncoder.com/2023/07/creating-a-debian-lxc-container-on-proxmox/), [2](https://www.horizoniq.com/blog/proxmox-lxc/)\]
- **Privileged vs. Unprivileged:** Containers can be *privileged* (root inside the container maps to root on the host) or *unprivileged* (safer, where root inside maps to an unprivileged user on the host). Proxmox community consensus generally recommends using unprivileged containers. If running privileged containers or nested services, enabling the **nesting** feature option is often required. \[[1](https://www.youtube.com/watch?v=c3fFC_HR1hI&t=1), [2](https://www.horizoniq.com/blog/proxmox-lxc/)\]

## Download a Template

Navigate in the Proxmox Web GUI to your storage (e.g., `local`), select **CT Templates**, and click **Templates** to download a Linux distribution template (like Debian or Ubuntu), I'm picking Debian 13.
![Downloading an LXC Container](../assets/img/posts/2026/2026-11-13-Installing-a-Debian-LXC/Proxmox_Debian_LXC.webp)

### Launch the Wizard

Right-click the Proxmox node and click **Create CT** (Create Container).
![CT Wizard](../assets/img/posts/2026/2026-11-13-Installing-a-Debian-LXC/CT_Wizard.png)

- **Configure Settings:**
- **General:** Set the Container ID, hostname, and root password.
- **Template:** Choose your downloaded OS template or OCI image.
- **Disks:** Specify root disk storage and size.
- **CPU/Memory:** Assign CPU cores and RAM/Swap limits.
- **Network:** Choose a network bridge (e.g., `vmbr0`)
- **Finalise and Start**

### Create an admin user and add packages

From the proxmox terminal login as root update and install sudo

```bash
apt update && apt upgrade
apt install sudo
```

Create a user and add them to the sudo group

```bash
adduser billy

# replace <username> with the added user you created previously.
adduser <username> sudo
```

## OS Security Hardening

### Install and Setup Automatic Updates

The purpose of unattended-upgrades is to keep the computer current with the latest security (and other) updates automatically. If you plan to use it, you should have some means to monitor your systems, such as installing the apt-listchanges package and configuring it to send you emails about updates.

Install by running the following command.

```bash
bash
```

```bash
sudo apt install -y unattended-upgrades apt-listchanges
```

```bash
echo "unattended-upgrades unattended-upgrades/enable_auto_updates boolean true" | sudo debconf-set-selections
```

```bash
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
```

Setup and enable automatic upgrades.

```bash
sudo tee /etc/apt/apt.conf.d/51auto-upgrades-local << 'EOF'
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
EOF
```

### Verify the package is installed and enabled

Run the following command to check the status of the `unattended-upgrades` service:

```bash
sudo systemctl status unattended-upgrades
```

*Verification:* Look for `active (running)` in green text in the output.

Check the periodic auto-upgrade configuration
Confirm that Debian is actually set to trigger the upgrades automatically by viewing the APT periodic configuration file:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

*Verification:* You should see both `APT::Periodic::Update-Package-Lists "1";` and `APT::Periodic::Unattended-Upgrade "1";` (the `"1"` means it runs daily).

```bash
sudo unattended-upgrade --dry-run --debug
```

Check the actual logs
To confirm that automated runs are happening in the background over time, check the dedicated log file:

```bash
sudo cat /var/log/unattended-upgrades/unattended-upgrades.log
```

*Verification:* You should see timestamped entries showing `INFO Starting unattended upgrades script` along with lists of checked repositories and upgraded packages (or `No packages found that can be upgraded unattended`).

### Confirm the systemd timer is active

Debian uses systemd timers to schedule the daily APT runs. Check that the timers are scheduled:

```bash
systemctl list-timers --all | grep apt-daily
```

*Verification:* You should see both `apt-daily.timer` and `apt-daily-upgrade.timer` listed with a future timestamp under the `NEXT` column.

### Enforce SSH Key Authentication

Create a specific key for your Hermes VM

```bash
cd .ssh
ssh-keygen -f id_ed25519_hermes -t ed25519
```

From your **local workstation**, copy your public key to the VM:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_hermes.pub hermes@<VM_IP>
```

**Verify** you can log in without a password in a new terminal, then create a hardened SSH drop-in config on the VM

```bash
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf << 'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
EOF
```

Restart the ssh service

```bash
sudo service ssh restart
```

### Install and setup UFW firewall

Install UFW (Uncomplicated FireWall) on your Debian system.

```bash
sudo apt install ufw
```

Allow ssh access access from internal networks only, do feel free to change this to suit your circumstances.

```bash
sudo ufw allow from 192.168.0.0/16 proto tcp  to any port 22
sudo ufw allow from 172.16.0.0/12 proto tcp to any port 22
sudo ufw allow from 10.0.0.0/8 proto tcp to any port 22
```

Start and enable ufw on boot.

```bash
sudo ufw enable
```

Check status

```bash
sudo ufw status
```

Your output should look something like this, depending on other services you've allowed.

```text
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       192.168.0.0/16            
22/tcp                     ALLOW       172.16.0.0/12             
22/tcp                     ALLOW       10.0.0.0/8                          
```

As a tested for myself, I ran nmap from another linux host against this install.

```text
sudo nmap -sT 192.168.20.5

Starting Nmap 7.98 ( https://nmap.org ) at 2026-11-19 13:41 +0000
Nmap scan report for 192.168.20.5 (192.168.20.5)
Host is up (0.00030s latency).
Not shown: 999 filtered tcp ports (no-response)
PORT   STATE SERVICE
22/tcp open  ssh
MAC Address: BC:24:11:D5:9C:66 (Proxmox Server Solutions GmbH)

Nmap done: 1 IP address (1 host up) scanned in 5.12 seconds
```

## References

- Linuxcontainers.org - [LXC Images](https://images.linuxcontainers.org/)
- Container and virtualization tools - [Containers and Virtual Tools](https://linuxcontainers.org/)
- 6 Must-Have [LXC Containers for Your Proxmox Homelab](https://proxmoxpulse.com/articles/proxmox-homelab-essential-lxc-containers/#container-5-jellyfin--self-hosted-media-server)
- UFW Cheat Sheet - [RTSP Blog](https://blog.rtsp.us/ufw-uncomplicated-firewall-cheat-sheet-a9fe61933330)
