# Intro

Opinionated guide to setting up Fedora Silverblue with clangd and vscodium/zed, for WebKit development, as quickly and repeatably as possible.

I use gnome and swing interchangeably 

Tested:
- x86_64
- WSL
- Arm64 (System76 Thelio Astra)

### Separate dev partition

I have an luks-encrypted btrfs volume called ~/Development, alongside my main installation. The passphrase is stored on my yubikey, configured to enter the password with a long-press.

I added this partition after setup, just to make everything simple.

This allows me to separate my development checkouts from my host system, as well as to add permission masking if need-be (for Yocto container stuff) in the future.

We make ~/wkdev-home, the container home folder. Inside it, we mount the Development partition.

```
blkid
sudo cryptsetup luksDump /dev/sda4
```

```
$ sudo cat /etc/crypttab
...
# One for each partition, main and development. This uuid matches luksDump.
luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15 UUID=luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15 none discard
```

```
sudo cryptsetup luksOpen /dev/sda4 luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15
sudo blkid # This uuid (for the /dev/mapper/luks-luks-cb2b40ef-44c2-4bab-94f7-bda5487b9d15) is what you use for fstab
```

```
$ cat /etc/fstab
...
#
# /etc/fstab
# Created by anaconda on Thu Jan  2 19:41:11 2025
#
# Accessible filesystems, by reference, are maintained under '/dev/disk/'.
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info.
#
# After editing this file, run 'systemctl daemon-reload' to update systemd
# units generated from this file.
#
UUID=dde61cfe-192d-416c-a72f-e8854f653b30   /                                           btrfs   subvol=root,compress=zstd:1,x-systemd.device-timeout=0   0 0 
UUID=f70979e4-ed32-4a61-baea-3cc82e301cb8   /boot                                       ext4    defaults                                                 1 2 
UUID=9763-FC29                              /boot/efi                                   vfat    umask=0077,shortname=winnt                               0 2 
UUID=dde61cfe-192d-416c-a72f-e8854f653b30   /var                                        btrfs   subvol=var,compress=zstd:1,x-systemd.device-timeout=0    0 0 
UUID=dde61cfe-192d-416c-a72f-e8854f653b30   /home                                       btrfs   subvol=home,compress=zstd:1,x-systemd.device-timeout=0   0 0 

UUID=0c41c49d-a0b8-4413-bb33-176c1c6e28b0   /var/home/jmichaud/wkdev-home/Development   btrfs   nofail,x-systemd.device-timeout=0                                                   0 0 
```

```
sudo systemctl daemon-reload
sudo mount -a -v # ensure everything is working

# Fixes SELinux relabeling warnings
sudo restorecon -Rv /var/home/jmichaud/wkdev-home/Development > /dev/null
sudo umount /var/home/jmichaud/wkdev-home/Development 
sudo mount -a -v

reboot
```


### Troubleshooting fstab
I messed up the SELinux labels when modifying the fstab entries, and needed to do the following to fix them. Note that this is a pretty dangerous command for silverblue.
```
sudo restorecon -Rv /etc
```

### Running other architectures via QEMU (i.e: armv7, arm64, riscv64)

```
sudo rpm-ostree install qemu-user-static # maybe: qemu qemu-kvm gnome-boxes
systemctl status systemd-binfmt.service
ls /proc/sys/fs/binfmt_misc

# Use the docker.io version
podman run --rm --privileged multiarch/qemu-user-static --reset -p yes

# Test it out
sudo podman run --arch riscv64 -it ubuntu # or arm, arm64
uname -a # Might match host kernel, if not using qemu
getconf LONG_BIT # Should be 32 for arm
ps -uax # Look for pid 1, qemu for qemu, bash for native
```

### Running another arch natively (armv7 on arm64)
In order to build and test the armv7 port, we want to run an armhf container on an arm64 workstation without emulation.
TODO

### Building custom sdk container for another arch

If there isn't already an image for your target platform, you can build one:

``` 
./scripts/host-only/wkdev-sdk-bakery --name wkdev-sdk --mode build --arch arm --tag "armtest" --verbose

# > 817a7fbafe7ccbd32f766778bbedb9aa17aa70dcf8feeb6f17ea45d47810a257

podman image tag 817a7fbafe7ccbd32f766778bbedb9aa17aa70dcf8feeb6f17ea45d47810a257 jmichaud/wkdev-sdk:armtest

# Debug issues:
# See "STEP X ... 73761c3b5d9" before failure, run:
podman run --pids-limit -1 -it 73761c3b5d9 /bin/bash
# Then manually follow the Containerfile step that failed.

# Test it
podman images
podman run --arch arm -it localhost/jmichaud/wkdev-sdk:armtest

# Now create the container
WKDEV_SDK_CONTAINER_REGISTRY="localhost" WKDEV_SDK_CONTAINER_REGISTRY_USER_NAME="jmichaud" ./scripts/host-only/wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/wkdev-home-32/" --arch "arm" --tag armtest --verbose
```

### Misc. podman notes

Moving image to/from root or to/from another computer
```
sudo podman push 99d2061646f731a9eb45ce8c4ebc41cdcd72bd573482bb7aec93ac918e470492 dir:/tmp/armtestimg
podman pull dir:/tmp/armtestimg
```

Change container runtime (needed when building from source):
```
sudo tee /etc/containers/containers.conf << HERE
[engine]
runtime="runc"
HERE
sudo systemctl restart podman
```

### AMDGPU kernel patches for Thelio Astra (Ampere Altra ARM64)
The included nvidia gpu did not play nicely with 32-bit containers unless I used software rendering + nouveau, which was unusable.

I installed an AMD Radeon RX 6500 XT 4GB, and then did the following via KVM:

```
sudo apt remove --purge systme76-driver* nvidia* libnvidia*
sudo apt install system76-driver

export $(dpkg-architecture -aarm64)
# Download kernel source using https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel, 6.11
# Do editconfig, y save exit, y save exit, etc... for each arch
# Edit changelog to add +local
# download/wget the patches here: https://github.com/AmpereComputing/linux-ampere-altra-erratum-pcie-65
# And this one: https://github.com/torvalds/linux/commit/eeb8fdfcf0901578c26ecfb11e814f36bc9a92f5
```

 I followed https://davidaugustat.com/linux/how-to-compile-linux-kernel-on-ubuntu to copy my kernel config:
```
cp -v /boot/config-$(uname -r) .config
make localmodconfig # pick defaults when asked
```

Then: https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel
```
fakeroot debian/rules clean
fakeroot debian/rules binary-headers binary-generic binary-perarch -j70
cd ..
sudo dpkg -i *.deb
```

Then, grub:
```
$ cat /etc/default/grub
# If you change this file, run 'update-grub' afterwards to update
# /boot/grub/grub.cfg.
# For full documentation of the options in this file, see:
#   info -f grub -n 'Simple configuration'

GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=countdown
GRUB_TIMEOUT=15
GRUB_DISTRIBUTOR=`( . /etc/os-release; echo ${NAME:-Ubuntu} ) 2>/dev/null || echo Ubuntu`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash pcie_aspm=off amdgpu.aspm=0 amdgpu.runpm=0 amdgpu.dcdebugmask=0x210"
GRUB_CMDLINE_LINUX=""

GRUB_SAVEDEFAULT=true
GRUB_DEFAULT=saved

# If your computer has multiple operating systems installed, then you
# probably want to run os-prober. However, if your computer is a host
# for guest OSes installed via LVM or raw disk devices, running
# os-prober can cause damage to those guest OSes as it mounts
# filesystems to look for things.
#GRUB_DISABLE_OS_PROBER=false

# Uncomment to enable BadRAM filtering, modify to suit your needs
# This works with Linux (no patch required) and with any kernel that obtains
# the memory map information from GRUB (GNU Mach, kernel of FreeBSD ...)
#GRUB_BADRAM="0x01234567,0xfefefefe,0x89abcdef,0xefefefef"

# Uncomment to disable graphical terminal
#GRUB_TERMINAL=console

# The resolution used on graphical terminal
# note that you can use only modes which your graphic card supports via VBE
# you can see them in real GRUB with the command `vbeinfo'
#GRUB_GFXMODE=640x480

# Uncomment if you don't want GRUB to pass "root=UUID=xxx" parameter to Linux
#GRUB_DISABLE_LINUX_UUID=true

# Uncomment to disable generation of recovery mode menu entries
#GRUB_DISABLE_RECOVERY="true"

# Uncomment to get a beep at grub start
#GRUB_INIT_TUNE="480 440 1"
GRUB_ENABLE_CRYPTODISK=y
```

```
sudo update-grub
```