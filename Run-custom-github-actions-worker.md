```
tmux
podman rm gh-runner-32
podman volume prune
podman run --pids-limit -1 -ti --arch armhf -v arm7vol:/var/run/containers/ -v arm7vol:/var/lib/containers/ --privileged=true --name gh-runner-32 --security-opt apparmor:unconfined ubuntu:noble /bin/bash

apt update; apt install -y podman fuse-overlayfs curl sudo nano
visudo (%sudo   ALL=(ALL:ALL) NOPASSWD: ALL)

sudo -i -u ubuntu

# Ensure this works
podman run -ti ubuntu

(OR: RUNNER_ALLOW_RUNASROOT=1 ./run.sh for gh runner)

[ GH instructions]


# To re-enter:
podman start gh-runner-32
podman attach gh-runner-32

# For native arch:

podman rm gh-runner-arm
podman volume prune
podman run --pids-limit -1 -ti --arch arm64 -v armvol:/var/run/containers/storage -v armvol:/var/lib/containers/storage --privileged=true --name gh-runner-arm --security-opt apparmor:unconfined ubuntu:noble /bin/bash

[ Follow GH instructions to add worker: https://github.com/justinmichaud/webkit-container-sdk/settings/actions/runners/new?arch=arm64&os=linux ]
```