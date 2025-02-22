Install Debian armhf 12 in a qemu armhf vm. 

Boot and install 64-bit kernel:
```
dpkg --add-architecture arm64
apt update
apt install linux-image-arm64:arm64
```

Then mount the hd in an arm64 vm. 