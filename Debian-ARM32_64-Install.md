Install Debian armhf 12 in a qemu armhf vm. 

Boot and install 64-bit kernel:
```
dpkg --add-architecture arm64
apt update
apt install linux-image-arm64:arm64
```

Then mount the hd in an arm64 vm:

- Load the 64-bit installer
- Press esc a bunch, then in the menu, select "load installer components," then "configure the network" and "execute a shell"
- `fdisk -l`

```
mount -t ext4 /dev/vda2 /mnt
mount /dev/vda1 /mnt/boot
chroot /mnt
apt install grub-efi-arm64:arm64
grub-install /dev/vda
update-grub

```