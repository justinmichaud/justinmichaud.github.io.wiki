```
tmux
podman run -ti --name gh-runner ghcr.io/actions/actions-runner:latest

OR

podman --storage-opt mount_program=/usr/bin/fuse-overlayfs --storage-opt ignore_chown_errors=true run -ti --name gh-runner ghcr.io/actions/actions-runner:latest

[ Follow GH instructions ]
```