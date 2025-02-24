Install Debian armhf 12 in a qemu armhf vm.

Map a shared folder to /home/jmichaud/Development

```
dpkg --add-architecture arm64
apt update
apt install linux-image-arm64:arm64
dpkg --remove-architecture arm64
mount -t virtiofs /home/jmichaud/Development /home/jmichaud/Development
cp /boot/* /home/jmichaud/
```

Then, configure direct kernel boot:

TODO

Debugging:

```
virsh domxml-to-native qemu-argv --domain debian12-arm
```

## Useless notes, don't bother:

Then mount the hd in an arm64 vm:

- Load the 64-bit installer
- Press esc a bunch, then in the menu, select "load installer components," then "configure the network" and "execute a shell"
- `fdisk -l`

```
mount -t ext4 /dev/vda2 /mnt
mount /dev/vda1 /mnt/boot/
chroot /mnt
apt remove --purge grub*
apt autoremove


```