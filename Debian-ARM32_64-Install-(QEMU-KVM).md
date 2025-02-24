Install Debian armhf 12 in a qemu armhf vm.

Map a shared folder to /home/jmichaud/Development

```
dpkg --add-architecture arm64
apt update
apt install linux-image-arm64:arm64
apt remove --purge grub
apt autoremove
apt install grub-efi-arm64:arm64
grub-install /dev/vda --target arm64-efi
dpkg --remove-architecture arm64

```

Then, create an ARM64 KVM vm with the disk image from above.

Mounting dev folder:
```
# In guest
mount -t virtiofs /home/jmichaud/Development /home/jmichaud/Development
```
