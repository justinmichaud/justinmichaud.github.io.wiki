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
# Arm64 host:
git clone git@github.com:qiongzhu/multiarch-on-aarch64.git
cd multiarch-on-aarch64
podman build -t multiarch-on-aarch64:latest -f Dockerfile .
podman run -it --rm --privileged multiarch-on-aarch64:latest

# Test it out
sudo podman run --arch riscv64 -it ubuntu # or arm, arm64
uname -a # Might match host kernel, if not using qemu
getconf LONG_BIT # Should be 32 for arm
ps -uax # Look for pid 1, qemu for qemu, bash for native
```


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

Follow https://docs.fedoraproject.org/en-US/quick-docs/kernel-build-custom/:

```
sudo dnf install fedpkg
fedpkg clone -a kernel
cd kernel
sudo dnf builddep kernel.spec

git switch f42
git pull
# To avoid conflicts with existing kernels, you can set a custom buildid by changing # define buildid .local to %define buildid .<your_custom_id_here> in kernel.spec.
Edit linux-kernel-test.patch, kernel-local

fedpkg local
```

```
jmichaud@localhost-live:~/kernel$ cat kernel-local 
CONFIG_ALTRA_ERRATUM_82288=y
# This file is intentionally left empty in the stock kernel. Its a nicety
# added for those wanting to do custom rebuilds with altered config opts.
```

To make linux-kernel-test.patch:
```
git clone git@github.com:torvalds/linux.git kernel-git
cd kernel-git
git checkout tags/v6.15
wget https://raw.githubusercontent.com/AmpereComputing/linux-ampere-altra-erratum-pcie-65/refs/heads/main/v6.13/0001-ampere-arm64-Add-a-fixup-handler-for-alignment-fault.patch
wget https://raw.githubusercontent.com/AmpereComputing/linux-ampere-altra-erratum-pcie-65/refs/heads/main/v6.13/0002-ampere-arm64-Work-around-Ampere-Altra-erratum-82288-.patch
git am -3 0001-ampere-arm64-Add-a-fixup-handler-for-alignment-fault.patch
git am -3 0002-ampere-arm64-Work-around-Ampere-Altra-erratum-82288-.patch
git diff HEAD~2 > ../kernel/linux-kernel-test.patch
cd ../kernel
```

Tested with 6.13. I added the two patches here (https://github.com/AmpereComputing/linux-ampere-altra-erratum-pcie-65) to my local patch file, and uncommented the .local buildid (as described in the docs).

Then I booted into the new kernel with grub, and my AMD card worked perfectly with wayland:

Grub:
```
sudo vi /etc/default/grub

GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_SAVEDEFAULT=true
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console serial"
GRUB_CMDLINE_LINUX="pcie_aspm=off amdgpu.aspm=0 amdgpu.runpm=0 quiet console=tty1 console=ttyS0,115200 mitigations=off"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true

```

Then:
```
sudo grub2-mkconfig --output=/boot/grub2/grub.cfg
```

### No video through OpenBMC with no monitor connected
Add nomodeset to grub options. Note that debian 13 uses update-grub instead of grub2-mkconfig.