```
tmux
rm -rf ~/intel
mkdir -p ~/intel/var/run/containers/storage
mkdir -p ~/intel/var/lib/containers/storage
podman rm gh-runner-intel
podman run -ti --arch amd64 -v ~/intel/var/run/containers/storage:/var/run/containers/storage -v ~/intel/var/lib/containers/storage:/var/lib/containers/storage --privileged=true --name gh-runner-intel --security-opt apparmor:unconfined ubuntu:noble /bin/bash

apt update; apt install -y podman fuse-overlayfs

# Ensure this works
podman run -ti ubuntu

# To re-enter:
podman start gh-runner-intel
podman attach gh-runner-intel

# For native arch:

rm -rf ~/arm
mkdir -p ~/arm/var/run/containers/storage
mkdir -p ~/arm/var/lib/containers/storage
podman rm gh-runner-arm
podman run -ti --arch arm64 -v ~/arm/var/run/containers/storage:/var/run/containers/storage -v ~/arm/var/lib/containers/storage:/var/lib/containers/storage --privileged=true --name gh-runner-arm --security-opt apparmor:unconfined ubuntu:noble /bin/bash

[ Follow GH instructions to add worker: https://github.com/justinmichaud/webkit-container-sdk/settings/actions/runners/new?arch=arm64&os=linux ]
```