Install proxmox
Configure community repository
Download ubuntu 24.04 template
Create unprivileged container, dhcp ipv4/ipv6, dns 1.1.1.1

Before starting, on host:
```
vi /etc/pve/lxc/100.conf
ADD:

lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```
Install tailscale in container

Run nextcloud:
```

```