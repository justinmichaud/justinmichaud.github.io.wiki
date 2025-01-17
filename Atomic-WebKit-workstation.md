# Intro

Opinionated guide to setting up Fedora Silverblue with clangd and vscodium, for WebKit development.

Tested:
- x86_64

Untested:
- Arm64

### Separate dev partition

I have an luks-encrypted btrfs volume called ~/Development, alongside my main installation. The passphrase is stored on my yubikey, configured to enter the password with a long-press.

This allows me to separate my development checkouts from my host system, as well as to add permission masking if need-be (for Yocto container stuff).

We make ~/wkdev-home, the container home folder. Inside it, we mount the Development partition.

Inside ~/wkdev-home/Development, we have:
- DebugVersion/OpenSource (WebKit checkout)
- ReleaseVersion/OpenSource
- wk-tools (my config repo: https://github.com/justinmichaud/wk-tools/)
- webkit-container-sdk (https://github.com/Igalia/webkit-container-sdk)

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

mkdir ~/tmp
mkdir ~/wkdev-home
mkdir ~/wkdev-home/Development
mkdir ~/wkdev-home/tmp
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

## WebKit container with VSCode
```
tee ~/wkdev-home/.wkdev-firstrun << HERE
echo "source ~/Development/wk-tools/bashrc" >> ~/.bashrc
echo "command script import ~/Development/DebugVersion/OpenSource/Tools/lldb/lldb_webkit.py" >> ~/.lldbinit
echo "command script import ~/Development/wk-tools/lldbinit.py" >> ~/.lldbinit

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

cp -r /host/home/jmichaud/.ssh ~/.ssh

/wkdev-sdk/scripts/container-only/wkdev-setup-vscode --yes
HERE

chmod +x ~/wkdev-home/.wkdev-firstrun
```

```
git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

echo "source /home/jmichaud/Development/wk-tools/bashrc" >> ~/.bashrc

sudo chmod 777 ~/wkdev-home
sudo chown -R jmichaud ~/wkdev-home
ln -s /home/jmichaud/wkdev-home/Development/ ~

cd ~/Development
git clone https://github.com/Igalia/webkit-container-sdk
cd ~/Development/webkit-container-sdk/
```

```
wkdev-create --name wkdev --create-home --home "/home/jmichaud/wkdev-home/" --attach
chcon -Rt svirt_sandbox_file_t ~/wkdev-home # TODO: is this needed?
```

## Build WebKit/JSC

```
wkdev-enter # Or use the VSCode terminal

# WebKit
build-webkit --debug --gtk --export-compile-commands

# JSCOnly with my helpers

source init-debug
rm -rf WebKitBuild

jscb

# Tools work too:
python3 Tools/Scripts/dump-class-layout -t WebKitBuild/JSCOnly/Debug/lib/libJavaScriptCore.so JavaScriptCore JSC::JSCell
```

### Troubleshooting fstab
I messed up the SELinux labels when modifying the fstab entries, and needed to do the following to fix them. Note that this is a pretty dangerous command for silverblue.
```
sudo restorecon -Rv /etc
```

### Running other architectures via QEMU

```
# Only required for testing on intel
rpm-ostree install distrobox
# https://github.com/89luca89/distrobox/blob/main/docs/useful_tips.md#using-podman-inside-a-distrobox
distrobox create --init --additional-packages "podman crun systemd" --name box --unshare-all
distrobox enter box

sudo usermod --add-subuids 10000-65536 $USER
sudo usermod --add-subgids 10000-65536 $USER
cat << EOF | sudo tee /etc/containers/containers.conf
[containers]
netns="host"
userns="host"
ipcns="host"
utsns="host"
cgroupns="host"
log_driver = "k8s-file"
[engine]
cgroup_manager = "cgroupfs"
events_logger="file"
EOF

sudo mount -t binfmt_misc binfmt_misc /proc/sys/fs/binfmt_misc
sudo systemctl unmask systemd-binfmt
sudo systemctl restart systemd-binfmt

systemctl status systemd-binfmt.service
ls /proc/sys/fs/binfmt_misc

sudo podman run --rm --privileged multiarch/qemu-user-static --reset -p yes
# pick the docker.io image

sudo rpm --restore shadow-utils
```

```
sudo rpm-ostree install qemu-user-static # qemu qemu-kvm gnome-boxes
podman run --rm --privileged multiarch/qemu-user-static --reset -p yes

# Test it out
sudo podman run --platform linux/arm64 -it ubuntu
uname -a
```

### Running another arch (native or qemu)
(TODO)
In order to build and test the armv7 port, we want to run an armhf container on an arm64 workstation without emulation. This should also work with qemu.

``` 
sudo WKDEV_SDK=`pwd` ./scripts/host-only/wkdev-sdk-bakery --name wkdev-sdk --mode build --arch arm --tag "armtest" --verbose

# > 99d2061646f731a9eb45ce8c4ebc41cdcd72bd573482bb7aec93ac918e470492

sudo podman push 99d2061646f731a9eb45ce8c4ebc41cdcd72bd573482bb7aec93ac918e470492 dir:/tmp/armtestimg
podman pull dir:/tmp/armtestimg
podman image tag 99d2061646f731a9eb45ce8c4ebc41cdcd72bd573482bb7aec93ac918e470492 jmichaud/wkdev-sdk:armtest
podman ls

WKDEV_SDK_CONTAINER_REGISTRY="localhost" WKDEV_SDK_CONTAINER_REGISTRY_USER_NAME="jmichaud" ./scripts/host-only/wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/wkdev-home-32/" --arch "arm" --tag armtest --verbose
```