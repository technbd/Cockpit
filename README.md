## Cockpit:

Cockpit is a web-based administration tool for Linux servers. It gives you a modern, browser-accessible interface to manage and monitor your system in real-time. It support Rocky Linux, RHEL, CentOS, Fedora, Debian, Ubuntu, and more. 



### Key Features of Cockpit
- **Web-based GUI** → Access via a browser (https://server-ip:9090).
- **System monitoring** → CPU, memory, disk, and network usage.
- **User and service management** → Add/remove users, start/stop services.
- **Software updates** → Install and update packages.
- **Storage management** → Manage partitions, RAID, LVM.
- **Logs & Diagnostics** → View system logs with filtering.
- **Networking** → Configure interfaces, bonds, VLANs, and firewall rules.
- **Containers & Virtualization** → Manage Docker, Podman, and KVM/QEMU (if enabled).
- **Multi-server management** → Connect and administer multiple servers from one Cockpit session.


### Install Cockpit (Rocky Linux / RHEL / CentOS):

```
dnf install cockpit -y
```


### Install Cockpit on Ubuntu:

```
apt install cockpit -y
```



```
systemctl enable cockpit.socket
systemctl start cockpit.socket

systemctl status cockpit.socket
```



### Accessing Cockpit:

Open your browser and go to: `https://<server-ip>:9090`  and enter system username (`root`) and password to login in the Cockpit. 









