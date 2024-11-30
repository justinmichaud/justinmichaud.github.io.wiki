This is a guide to building an image for the rpi3 / rpi4 to evaluate performance of WPE.

https://github.com/Igalia/meta-wpe-image

## Hardware

- Raspberry pi 3B+ or 4
- Monitor or 7 inch PI HDMI screen
- Official power adapter (this is very important)
- USB 3.0 stick

Power is a constant challenge with the PI. Use the official adapter.

Optional:
HDMI switcher, USB switcher

## Build

Checkout meta-wpe-image.

(Caching): 
```
cat bashrc
```

```
# Export shared directories for yocto caches
export DL_DIR="${HOME}/.cache/yocto/downloads"
export SSTATE_DIR="${HOME}/.cache/yocto/sstate"
export BB_ENV_PASSTHROUGH_ADDITIONS="${BB_ENV_PASSTHROUGH_ADDITIONS} DL_DIR SSTATE_DIR"
```

```
# If you use the docker container from the other instructions for building from ToT WebKit
sudo chmod 777 ~/.cache/yocto -R
```

Follow the instructions up to Building the image: https://github.com/Igalia/meta-wpe-image

Alterations:
```
YOCTO_RELEASE="nanbield"
echo "LICENSE_FLAGS_ACCEPTED = \"synaptics-killswitch commercial\"" >> conf/local.conf 
```



### Flashing the image

```
sudo apt install cloud-guest-util bmap-tools

sudo umount /media/jmichaud/*

export DEVICESDCARD=/dev/mmcblk0
sudo /bin/bash -c "DEVICESDCARD=$DEVICESDCARD WEBKIT_CROSS_BUILT_IMAGES="/WebKit/Yocto/OpenSource/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/webkit-dev-ci-tools.*" Tools/yocto/deploy_image_scripts/wic-to-sdcard.sh"
sync

```

### Flashing to USB stick instead of sd card
For performance, we are flashing to a USB stick instead of an SD card.

If you have an older pi 3, you need to change `echo program_usb_boot_mode=1 | sudo tee -a /boot/config.txt` from a working sd card image first.

Change /boot/cmdline.txt to /dev/sda2, also boot to /dev/sda1 in root/etc/fstab after flashing the image.

### Running WebKit
On your pi, user is root, there is no password.

We will add these instructions to the bash history first, so that you don't need to type them out.

```
cat << HERE > bash_history.txt
echo "weston ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/weston

# Copy and paste this for natural scrolling
sudo tee -a /etc/xdg/weston/weston.ini <<'PI'
[libinput]
natural-scroll=true
PI

systemctl start weston
# in graphical shell now
/usr/bin/cog-fdo-exported-wayland https://wpewebkit.org
scp bash_history.txt root@raspberrypi3:/home/weston/.bash_history && scp bash_history.txt root@raspberrypi3:/home/root/.bash_history && rm bash_history.txt
```

### Ubuntu 22.04 users: fsck errors
If you get errors when flashing your sd card, you can do it from a docker container:
```
/dev/sdb2 has unsupported feature(s): FEATURE_C12

sudo docker run --privileged -ti --rm -v /WebKit/cache/yocto:/root/.cache/yocto:z -v /WebKit/Yocto/:/root/Yocto:z -v /WebKit/yoctobashrc:/root/.bashrc:z mcr.microsoft.com/devcontainers/base:ubuntu-24.04 /bin/bash

tune2fs -O ^orphan_file /dev/sdb2

```