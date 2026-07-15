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

Checkout upstream WebKit, wpe-2.46 branch. My WebKit checkout is located at ~/Development/ (see workstation setup guide).

All of this is done inside the webkit container sdk:
```
wkdev-enter
```

(Caching): 
```
cat ~/.bashrc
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
cd ~/Development/Yocto/OpenSource/
rm -rf WebKitBuild

apt install -y \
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
        cmake liblz4-tool

# VERY IMPORTANT******
unset CPATH C_INCLUDE_PATH CPLUS_INCLUDE_PATH OBJC_INCLUDE_PATH PKG_CONFIG_PATH PKG_CONFIG_LIBDIR LD_LIBRARY_PATH

Tools/Scripts/build-webkit --wpe --release --cross-target=rpi3-32bits-mesa --cmakeargs="-DENABLE_MINIBROWSER=ON"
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


# outside container

# If you built your image on a remote machine, use scp to copy the image to your local machine

# On pi
mkdir -p WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image
# On another machine
scp arm64:~/Development/Yocto/OpenSource/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/* /WebKit/WebKit/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/

sudo apt install cloud-guest-util bmap-tools

sudo umount /media/jmichaud/*

export DEVICESDCARD=/dev/mmcblk0
sudo /bin/bash -c "DEVICESDCARD=$DEVICESDCARD WEBKIT_CROSS_BUILT_IMAGES="/WebKit/Yocto/OpenSource/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/webkit-dev-ci-tools.*" Tools/yocto/deploy_image_scripts/wic-to-sdcard.sh"
sync
sudo udisksctl power-off -b $DEVICESDCARD


If you need to work around sd card issues:
scp moose:/home/jmichaud/Development/64/Development/ReleaseVersion/OpenSource/WebKitBuild/CrossToolChains/rpi3-32bits-mesa/build/image/webkit-dev-ci-tools.wic.xz ~/Downloads
export WICIMAGE="/home/jmichaud/Downloads/webkit-dev-ci-tools.wic.xz"
export DEVICESDCARD=/dev/mmcblk0
export SECONDPART="${DEVICESDCARD}p2"
cat "${WICIMAGE}" | xz -dc | sudo dd bs=4k status=progress of="${DEVICESDCARD}"
sudo growpart "${DEVICESDCARD}" 2
sudo resize2fs "${SECONDPART}"

```

### Updating your WebKit build using scp
On your pi, user is root, there is no password.

We will add these instructions to the bash history first, so that you don't need to type them out.

We also plug in a formatted ext4 USB stick, to mount as /WebKit, for extra storage.

```
cat << HERE > bash_history.txt
echo "weston ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/weston
chmod +s /bin/bwrap

printf "[libinput]\nnatural-scroll=true\n[core]\nidle-time=0\n[shell]\nlocking=false\n[input-method]\npath=\n" | sudo tee -a /etc/xdg/weston/weston.ini

systemctl stop netdata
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
Tools/Scripts/run-minibrowser --wpe "https://browserbench.org/Speedometer3.1/?startAutomatically=true" -P wl
Tools/Scripts/run-minibrowser --wpe "https://browserbench.org/Speedometer2.1/InteractiveRunner.html?startAutomatically" -P wl
Tools/Scripts/run-minibrowser --wpe "https://browserbench.org/JetStream3.0/?startAutomatically=1" -P wl
Tools/Scripts/run-minibrowser --wpe "https://browserbench.org/JetStream2.2/?report=true" -P wl

# For faking a keyboard over ssh
python3 -c "import fcntl,os,struct,signal; IOC=lambda d,t,nr,size:(d<<30)|(size<<16)|(t<<8)|nr; U=ord('U'); fd=os.open('/dev/uinput',os.O_WRONLY|os.O_NONBLOCK); fcntl.ioctl(fd,IOC(1,U,100,4),1); fcntl.ioctl(fd,IOC(1,U,101,4),1); os.write(fd,struct.pack('=80s4HI256i',b'cog-fake-seat',3,1,1,1,0,*([0]*256))); fcntl.ioctl(fd,IOC(0,U,1,0),0); signal.pause()" &

# cleanup
pkill -f "signal.pause"

# Alternatively, for debugging
JSC_validateOptions=1 WEBKIT_EXEC_PATH=/WebKit/WebKit/WebKitBuild/WPE/Release/bin WEBKIT_INJECTED_BUNDLE_PATH=/WebKit/WebKit/WebKitBuild/WPE/Release/lib LD_LIBRARY_PATH=/WebKit/WebKit/WebKitBuild/WPE/Release/lib COG_MODULEDIR=/WebKit/WebKit/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/platform /WebKit/WebKit/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/launcher/cog --enable-write-console-messages-to-stdout=1 https://jacobdeichert.github.io/wasm-astar/
HERE
scp bash_history.txt root@raspberrypi:/home/weston/.bash_history && scp bash_history.txt root@raspberrypi:/home/root/.bash_history && rm bash_history.txt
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

# Potential RPI3 workaround
```
# --- one-time host config (reclaims RAM + persistent swap; needs a reboot) ---
  sudo sed -i 's/^gpu_mem=.*/gpu_mem=64/' /boot/config.txt   # or add gpu_mem=64 if absent
  sudo fallocate -l 1G /WebKit/swapfile && sudo chmod 600 /WebKit/swapfile && sudo mkswap /WebKit/swapfile
  grep -q /WebKit/swapfile /etc/fstab || echo '/WebKit/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
  sudo reboot

  # --- before each benchmark run ---
  sudo systemctl stop netdata          # frees ~680MB
  sudo swapon -a                       # ensure swap is on
  # force software rasterization so WebKit never touches the hang-prone vc4 GPU:
  LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=softpipe \
    Tools/Scripts/run-minibrowser --wpe "https://browserbench.org/Speedometer3.1/?startAutomatically=true" -P wl
```

# Building with custom kernel options

Use custom meta-webkit checkout:
```
diff --git a/Tools/yocto/rpi/bblayers-local.conf b/Tools/yocto/rpi/bblayers-local.conf
new file mode 100644
index 000000000000..09fde826e4da
--- /dev/null
+++ b/Tools/yocto/rpi/bblayers-local.conf
@@ -0,0 +1,23 @@
+# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf
+# changes incompatibly
+POKY_BBLAYERS_CONF_VERSION = "2"
+
+BBPATH = "${TOPDIR}"
+BBFILES ?= ""
+
+BBLAYERS ?= " \
+  %(BSPDIR)s/sources/poky/meta \
+  %(BSPDIR)s/sources/poky/meta-poky \
+  %(BSPDIR)s/sources/poky/meta-yocto-bsp \
+  %(BSPDIR)s/sources/meta-openembedded/meta-gnome \
+  %(BSPDIR)s/sources/meta-openembedded/meta-multimedia \
+  %(BSPDIR)s/sources/meta-openembedded/meta-networking \
+  %(BSPDIR)s/sources/meta-openembedded/meta-oe \
+  %(BSPDIR)s/sources/meta-openembedded/meta-perl \
+  %(BSPDIR)s/sources/meta-openembedded/meta-python \
+  %(BSPDIR)s/sources/meta-openembedded/meta-webserver \
+  /home/jmichaud/Development/meta-webkit \
+  %(BSPDIR)s/sources/meta-clang \
+  %(BSPDIR)s/sources/meta-browser/meta-chromium \
+  %(BSPDIR)s/sources/meta-raspberrypi \
+  "
diff --git a/Tools/yocto/targets.conf b/Tools/yocto/targets.conf
index ede39b37badd..8107dcef58c6 100644
--- a/Tools/yocto/targets.conf
+++ b/Tools/yocto/targets.conf
@@ -80,6 +80,15 @@ image_types = tar.xz wic.xz wic.bmap
 patch_file_path = meta-openembedded_and_meta-webkit.patch
 environment[BUILD_WEBKIT_ARGS] = --no-fatal-warnings --cmakeargs="-DENABLE_WPE_QT_API=OFF -DENABLE_DOCUMENTATION=OFF -DENABLE_INTROSPECTION=OFF -DBWRAP_EXECUTABLE=/usr/bin/bwrap -DDBUS_PROXY_EXECUTABLE=/usr/bin/xdg-dbus-proxy"
 
+[rpi4-64bits-mesa-local]
+repo_manifest_path = rpi/manifest.xml
+conf_bblayers_path = rpi/bblayers-local.conf
+conf_local_path = rpi/local-rpi4-64bits-mesa.conf
+image_basename = webkit-dev-ci-tools
+image_types = tar.xz wic.xz wic.bmap
+patch_file_path = meta-openembedded_and_meta-webkit.patch
+environment[BUILD_WEBKIT_ARGS] = --no-fatal-warnings --cmakeargs="-DENABLE_WPE_QT_API=OFF -DENABLE_DOCUMENTATION=OFF -DENABLE_INTROSPECTION=OFF -DBWRAP_EXECUTABLE=/usr/bin/bwrap -DDBUS_PROXY_EXECUTABLE=/usr/bin/xdg-dbus-proxy"
+
 [qemu-riscv64]
 repo_manifest_path = riscv/manifest.xml
 conf_bblayers_path = riscv/bblayers.conf
```

```
sudo apt install screen
Tools/Scripts/cross-toolchain-helper --cross-target rpi4-64bits-mesa --bitbake-dev-shell
bitbake -c menuconfig virtual/kernel

General -> Configure standard kernel options (should already be selected)
Kernel features -> page size -> 16KB
Kernel -> virtual address space size -> 36-bit

bitbake -c diffconfig virtual/kernel
mkdir ~/Development/meta-webkit/recipes-kernel/ && mkdir -p ~/Development/meta-webkit/recipes-kernel/linux/linux-raspberrypi/ && cp  /home/jmichaud/Development/Yocto/OpenSource/WebKitBuild/CrossToolChains/rpi4-64bits-mesa/build/tmp/work/raspberrypi4_64-poky-linux/linux-raspberrypi/6.6.22+git/fragment.cfg ~/Development/meta-webkit/recipes-kernel/linux/linux-raspberrypi/36bit.cfg

tee ~/Development/meta-webkit/recipes-kernel/linux/linux-raspberrypi_%.bbappend <<'EOF'
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI += "file://36bit.cfg"
EOF

(exit bitbake)

rm -rf WebKitBuild
unset LD_LIBRARY_PATH
Tools/Scripts/build-webkit --wpe --release --cross-target=rpi4-64bits-mesa-local --cmakeargs="-DENABLE_MINIBROWSER=ON" --cmakeargs="-DCMAKE_BUILD_TYPE=RelWithDebugInfo"
```