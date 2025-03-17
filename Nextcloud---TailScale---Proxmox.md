In tailscale admin page, enable HTTPS certificates.

Go to https://login.tailscale.com/admin/acls/file
Add:
```
	"tagOwners": {
		"tag:nextcloud": ["autogroup:admin"], // Or whatever you've set for $TS_EXTRA_ARGS
	},
```
Add nextcloud tag to container once added below.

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
TS_HOSTNAME=nc # Hostname in Tailnet (not the host box)
NC_DOMAIN=nc.tail4236a7.ts.net # Format: {$TS_HOSTNAME}.{$tailnetdomain}.ts.net
TS_AUTH_KEY=tskey-client-{snip} # OAuth client key recommended
TS_EXTRA_ARGS=--advertise-tags=tag:nextcloud # For OAuth client key usage
```

Restart bash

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
https://github.com/nextcloud/all-in-one/discussions/5439

```
curl -fsSL https://get.docker.com | sudo sh
vi compose.yml
vi Caddyfile
vi Caddy.Dockerfile

docker compose up --build --wait
docker compose logs --follow
```

Visit https://100.111.102.125:8080 and follow setup, using nextcloud.tail4236a7.ts.net as domain name

Visit https://nc.tail4236a7.ts.net/

# Sharelatex tips:

```
docker exec -it sharelatex bash
wget http://mirror.ctan.org/systems/texlive/tlnet/update-tlmgr-latest.sh
chmod +x update-tlmgr-latest.sh
./update-tlmgr-latest.sh -- --update

<exit>

docker exec sharelatex tlmgr install scheme-full

bin/down
docker commit sharelatex sharelatex/sharelatex:with-texlive-full
(edit version file)
echo 5.0.3-with-texlive-full > config/version
```