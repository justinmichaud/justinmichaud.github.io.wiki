This build is useful for getting better performance out of the rpi.

![image of desktop setup](https://github.com/justinmichaud/justinmichaud.github.io/blob/master/img/yokto.jpg?raw=true)

https://github.com/Igalia/meta-webkit/wiki/WPE

https://github.com/Igalia/meta-webkit/wiki/PerformanceTips

https://github.com/Igalia/meta-webkit/wiki/RPi

https://github.com/WebKit/WebKit/tree/main/Tools/yocto

## Hardware

- Raspberry pi 3B+ or 4
- Monitor or 7 inch PI HDMI screen
- Official power adaptor (this is very important)
- USB stick
- SD Card or USB stick

If you will use two usb sticks (and no SD card), make sure that the bootable USB stick is plugged in to the pi first when booting.

Power is a constant challenge with the PI. Use the official adaptor.

Optional:
HDMI switcher, USB switcher

## Build

Checkout upstream WebKit, wpe-2.46 branch. My WebKit checkout is located at /WebKit/ on my laptop running Fedora.

(Caching): 
```
cat yoctobashrc
```

```
# Export shared directories for yocto caches
export DL_DIR="${HOME}/.cache/yocto/downloads"
export SSTATE_DIR="${HOME}/.cache/yocto/sstate"
export BB_ENV_PASSTHROUGH_ADDITIONS="${BB_ENV_PASSTHROUGH_ADDITIONS} DL_DIR SSTATE_DIR"
```

Fix issues with keys changing:
```
cat ~/.ssh/config
```

```
Host raspberrypi3
  HostName raspberrypi3
  User root
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null

 Host raspberrypi4
  HostName raspberrypi4
  User root
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
```

```
# Fedora only (SELinux stuff)
chcon -Rt svirt_sandbox_file_t /WebKit/Yocto/
chcon -Rt svirt_sandbox_file_t /WebKit/yoctobashrc

sudo docker run -ti --rm -v /WebKit/cache/yocto:/root/.cache/yocto:z -v /WebKit/Yocto/:/root/Yocto:z -v /WebKit/yoctobashrc:/root/.bashrc:z mcr.microsoft.com/devcontainers/base:ubuntu-22.04 /bin/bash

# Confirm everything is her
ls /root/.cache/yocto/
ls /root/Yocto/OpenSource/
cat /root/.bashrc
echo $DL_DIR

git config --global user.email "no" && git config --global user.name "no" && apt update && apt install -y \
    	gawk \
    	wget \
    	git-core \
    	subversion \
    	diffstat \
    	unzip \
    	sysstat \
    	texinfo \
    	build-essential \
    	chrpath \
    	socat \
    	python3 \
    	python3-pip \
    	python3-pexpect \
    	xz-utils  \
    	locales \
    	cpio \
    	iputils-ping \
    	python3-git \
    	python3-jinja2 \
    	python3-virtualenv \
    	lz4 \
    	zstd \
    	file \
        cmake

useradd user -d /root && chown -R user /root && sudo -i -u user /bin/bash

cd /root/Yocto/OpenSource/
rm -rf WebKitBuild
Tools/Scripts/build-webkit --wpe --release --cross-target=rpi3-32bits-mesa --cmakeargs="-DENABLE_MINIBROWSER=ON -DENABLE_WPE_1_1_API=OFF -DENABLE_WPE_PLATFORM=ON"
```

### Debugging bitbake issues

(from inside the docker container)
```
Tools/Scripts/cross-toolchain-helper --cross-target=rpi3-32bits-mesa --bitbake-dev-shell
bitbake boost # as an example
```

### Flashing the image

```
Tools/Scripts/cross-toolchain-helper --cross-target=rpi3-32bits-mesa --build-image
Tools/CISupport/built-product-archive --platform=wpe --release --cross-target=rpi3-32bits-mesa archive


# outside docker container

# If you built your image on a remote machine, use scp to copy the image to your local machine
# On pi
mkdir -p WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image
# On another machine
scp arm64:~/WebKit/Yocto/OpenSource/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/* /WebKit/WebKit/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/

sudo apt install cloud-guest-util bmap-tools

sudo umount /media/jmichaud/*

export DEVICESDCARD=/dev/mmcblk0
sudo /bin/bash -c "DEVICESDCARD=$DEVICESDCARD WEBKIT_CROSS_BUILT_IMAGES="/WebKit/Yocto/OpenSource/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/webkit-dev-ci-tools.*" Tools/yocto/deploy_image_scripts/wic-to-sdcard.sh"
sync

```

### Updating your WebKit build using scp
On your pi, user is root, there is no password.

We will add these instructions to the bash history first, so that you don't need to type them out.

We also plug in a formatted ext4 USB stick, to mount as /WebKit, for extra storage.

```
cat << HERE > bash_history.txt
echo "weston ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/weston
chmod +s /bin/bwrap

# Copy and paste this for natural scrolling
sudo tee -a /etc/xdg/weston/weston.ini <<'PI'
[libinput]
natural-scroll=true
PI

systemctl start weston
# in graphical shell now
sudo mkdir -p /WebKit
sudo mount /dev/sda1 /WebKit
git clone --depth 1 --branch wpe-2.46 https://github.com/WebPlatformForEmbedded/WPEWebKit.git
cd /WebKit/WebKit
mkdir WebKitBuild
# ... upload archive to pi from host (instructions below)
Tools/CISupport/built-product-archive --platform=wpe --release extract
source <(strings /proc/\$(pidof weston-desktop-shell)/environ | grep -P '(XDG_RUNTIME_DIR|WAYLAND_DISPLAY)') && export XDG_RUNTIME_DIR && export WAYLAND_DISPLAY
Tools/Scripts/run-minibrowser --wpe -P wl
# In another terminal
/WebKit/WebKit/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/launcher/cogctl open https://browserbench.org

# Alternatively, for debugging
JSC_validateOptions=1 WEBKIT_EXEC_PATH=/WebKit/WebKit/WebKitBuild/WPE/Release/bin WEBKIT_INJECTED_BUNDLE_PATH=/WebKit/WebKit/WebKitBuild/WPE/Release/lib LD_LIBRARY_PATH=/WebKit/WebKit/WebKitBuild/WPE/Release/lib COG_MODULEDIR=/WebKit/WebKit/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/platform /WebKit/WebKit/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/launcher/cog --enable-write-console-messages-to-stdout=1 open https://jacobdeichert.github.io/wasm-astar/
HERE
scp bash_history.txt root@raspberrypi3:/home/weston/.bash_history && scp bash_history.txt root@raspberrypi3:/home/root/.bash_history && rm bash_history.txt
```

On host:
```
# In docker
Tools/Scripts/build-webkit --wpe --release --cross-target=rpi3-32bits-mesa --cmakeargs="-DENABLE_MINIBROWSER=ON -DENABLE_WPE_1_1_API=OFF -DENABLE_WPE_PLATFORM=ON"
Tools/CISupport/built-product-archive --platform=wpe --release --cross-target=rpi3-32bits-mesa archive
# Outside docker
scp WebKitBuild/release.zip root@raspberrypi3:/WebKit/WebKit/WebKitBuild/release.zip
```

### Flashing to USB stick instead of sd card
If you have an older pi 3, you need to change `echo program_usb_boot_mode=1 | sudo tee -a /boot/config.txt` from a working sd card image first.

Change /boot/cmdline.txt to /dev/sda2, also boot to /dev/sda1 in root/etc/fstab after flashing the image.

### Ubuntu 22.04 users: fsck errors
If you get errors when flashing your sd card, you can do it from a docker container:
```
/dev/sdb2 has unsupported feature(s): FEATURE_C12

sudo docker run --privileged -ti --rm mcr.microsoft.com/devcontainers/base:ubuntu-24.04 /bin/bash
tune2fs -O ^orphan_file /dev/sdb2

```