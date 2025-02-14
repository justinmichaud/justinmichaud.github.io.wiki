# Intro

Opinionated guide to setting up Fedora Silverblue with clangd and vscodium/zed, for WebKit development, as quickly and repeatably as possible.

I use gnome and swing interchangeably 

Tested:
- x86_64 (Dell Latitude 7350 Detachable)
- WSL (skipping the separate partition)

Untested:
- Arm64 (System76 Thelio Astra)

### Separate dev partition

I have an luks-encrypted btrfs volume called ~/Development, alongside my main installation. The passphrase is stored on my yubikey, configured to enter the password with a long-press.

I added this partition after setup, just to make everything simple.

This allows me to separate my development checkouts from my host system, as well as to add permission masking if need-be (for Yocto container stuff) in the future.

We make ~/wkdev-home, the container home folder. Inside it, we mount the Development partition.

Inside ~/wkdev-home/Development, we have:
- DebugVersion/OpenSource (WebKit checkout)
- ReleaseVersion/OpenSource
- wk-tools (my config repo, mostly for JSCOnly development: https://github.com/justinmichaud/wk-tools/)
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

Settings:
```

rpm-ostree install sway-config-fedora # Add a swing session

cd ~/Development && git checkout git@github.com:Igalia/webkit-container-sdk.git && cd webkit-container-sdk && git remote add fork git@github.com:justinmichaud/webkit-container-sdk.git && git fetch fork && git checkout justin-workstation

# Gnome settings
cd ~/Development/wk-tools/gnome-config/ && ./gnome.sh

# OR: sway settings
mkdir -p ~/.config/sway/
echo "include ~/Development/wk-tools/sway/config" > ~/.config/sway/config 

# Set up apps and other settings
cd ~/Development/wk-tools/gnome-config/ && ./apps.sh

# General config
cp -R ~/Development/wk-tools/configs/ssh/* ~/.ssh

# SSH key with security key
ssh-keygen -t ed25519-sk -C "jmichaud@igalia.com"
```

## WebKit container with VSCode
```
tee ~/wkdev-home/.wkdev-firstrun << HERE
#!/bin/bash
echo "source ~/Development/wk-tools/bashrc" >> ~/.bashrc
echo "command script import ~/Development/DebugVersion/OpenSource/Tools/lldb/lldb_webkit.py" >> ~/.lldbinit
echo "command script import ~/Development/wk-tools/lldbinit.py" >> ~/.lldbinit

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

cp -r /host/home/jmichaud/.ssh ~/.ssh

sudo apt install libdigest-crc-perl netcat-traditional

/wkdev-sdk/scripts/container-only/wkdev-setup-zed --yes

# gh client
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
        && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y

HERE

chmod +x ~/wkdev-home/.wkdev-firstrun
```

```
git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

echo "source /home/jmichaud/Development/wk-tools/bashrc" >> ~/.bashrc
cp /home/jmichaud/Development/wk-tools/configs/.lldbinit ~/.lldbinit

sudo chmod 777 ~/wkdev-home
sudo chown -R jmichaud ~/wkdev-home
ln -s /home/jmichaud/wkdev-home/Development/ ~

cd ~/Development
git clone https://github.com/Igalia/webkit-container-sdk
cd ~/Development/webkit-container-sdk/
```

```
wkdev-create --name wkdev --create-home --home "/home/jmichaud/wkdev-home/"
chcon -Rt svirt_sandbox_file_t ~/wkdev-home # TODO: is this needed?
wkdev-enter --name wkdev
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