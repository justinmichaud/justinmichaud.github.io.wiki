In tailscale admin page, enable HTTPS certificates.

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

Configure env:
```
nano /root/.bashrc                                                                    
TS_HOSTNAME=nextcloud # Hostname in Tailnet
NC_DOMAIN=nextcloud.tail4236a7.ts.net # Format: {$TS_HOSTNAME}.{$tailnetdomain}.ts.net
TS_AUTH_KEY=tskey-client-{snip} # OAuth client key recommended
TS_EXTRA_ARGS=--advertise-tags=tag:nextcloud # For OAuth client key usage
```


Reset docker:
```
docker compose down
docker kill $(docker ps -q)
docker remove $(docker ps -q -a)
docker rmi $(docker image ls -q)
docker volume remove $(docker volume ls -q)
docker network remove $(docker network ls -q)
docker system prune -a --volumes

sudo systemctl restart docker
```

Run nextcloud:
```
docker run --init --sig-proxy=false --name nextcloud-aio-mastercontainer --restart always --publish 80:80 --publish 8080:8080 --publish 8443:8443 --volume nextcloud_aio_mastercontainer:/mnt/docker-aio-config --volume /var/run/tailscale/tailscaled.sock:/var/run/tailscale/tailscaled.sock --volume /var/run/docker.sock:/var/run/docker.sock:ro nextcloud/all-in-one:latest
```

Visit https://nextcloud.tail4236a7.ts.net:8443/