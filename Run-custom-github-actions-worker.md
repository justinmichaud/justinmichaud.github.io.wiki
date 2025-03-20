```
tmux
podman run -ti --name gh-runner ghcr.io/actions/actions-runner:latest

OR

podman run --security-opt apparmor:unconfined -ti --name gh-runner ghcr.io/actions/actions-runner:latest

[ Follow GH instructions ]
```