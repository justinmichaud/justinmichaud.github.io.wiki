Install Debian armhf 12 in a qemu armhf vm.

Map a shared folder to /home/jmichaud/Development

```
dpkg --add-architecture arm64
apt update
apt install linux-image-arm64:arm64
apt remove --purge grub
apt autoremove
apt install grub-efi-arm64:arm64
apt remove shim-signed
dpkg -a --configure
grub-install /dev/vda --target arm64-efi

apt install xfce4
```

Then, create an ARM64 KVM vm with the disk image from above.

```
Shell>FS0:
FS0:>\EFI\debian\shimaa64.efi
```
Then pick Advanced options -> aarch64 kernel

```
TODO fix grub
```

Mounting dev folder:
```
# In guest
mount -t virtiofs /home/jmichaud/Development /home/jmichaud/Development
```
