This my opinionated guide to setting up a WebKit dev container.

Inside ~/Development, we have:
- 64/Development/
-- DebugVersion/OpenSource (WebKit checkout)
-- ReleaseVersion/OpenSource (WebKit checkout)
-- Yocto/OpenSource (WebKit checkout)
-- buildroot (From WPE project)
-- wk-tools (my config repo, mostly for JSCOnly development)
- 32/Development/
-- ^ same
- wk-tools
- webkit-container-sdk

```
# General config
cp -R ~/Development/wk-tools/configs/ssh/* ~/.ssh

# SSH key with security key
ssh-keygen -t ed25519-sk -C "jmichaud@igalia.com"

# Add to GitHub, GitLab, SSH remotes

mkdir ~/tmp
mkdir ~/Development
mkdir ~/tmp
sudo chmod 777 ~/Development
sudo chown -R jmichaud ~/Development
mkdir ~/Development/DebugVersion
mkdir ~/Development/ReleaseVersion
mkdir ~/Development/Yocto

sudo apt install -y git

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

echo "source /home/jmichaud/Development/wk-tools/bashrc" >> ~/.bashrc
echo "source ~/Development/webkit-container-sdk/register-sdk-on-host.sh" >> ~/.profile
cp /home/jmichaud/Development/wk-tools/configs/.lldbinit ~/.lldbinit

cd ~/Development/DebugVersion && git clone git@github.com:WebKit/WebKit.git OpenSource && cd OpenSource && git remote add wpe git@github.com:WebPlatformForEmbedded/WPEWebKit.git && git remote add fork git@github.com:justinmichaud/WebKit.git && git remote add igalia ssh://git@gitlab.igalia.com:4429/teams/compilers/javascriptcore/web-kit.git && git fetch -a

cp -R ~/Development/DebugVersion/OpenSource ~/Development/ReleaseVersion
cp -R ~/Development/DebugVersion/OpenSource ~/Development/Yocto

cd ~/Development && git clone git@github.com:Igalia/webkit-container-sdk.git && cd webkit-container-sdk && git remote add fork git@github.com:justinmichaud/webkit-container-sdk.git && git fetch -a && git checkout justin-workstation

cd ~/Development && git clone git@github.com:justinmichaud/wk-tools.git

cd ~/Development && git clone git@github.com:WebPlatformForEmbedded/buildroot.git && cd buildroot && git remote add fork git@github.com:justinmichaud/buildroot.git && git fetch -a

# Gnome settings
cd ~/Development/wk-tools/gnome-config/ && ./gnome.sh

# Sway settings
mkdir -p ~/.config/sway/
echo "include ~/Development/wk-tools/sway/config" > ~/.config/sway/config 

# Set up apps and other settings (fedora silverblue only)
cd ~/Development/wk-tools/gnome-config/ && ./apps.sh

```


## WebKit container with VSCode or Zed
```
tee ~/Development/64/.wkdev-firstrun << HERE
#!/bin/bash
sudo chown -R jmichaud ~
echo "source ~/Development/wk-tools/bashrc" >> ~/.bashrc
echo "command script import ~/Development/DebugVersion/OpenSource/Tools/lldb/lldb_webkit.py" >> ~/.lldbinit
echo "command script import ~/Development/wk-tools/lldbinit.py" >> ~/.lldbinit

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

cp -r /host/home/jmichaud/.ssh ~/.ssh

sudo apt install -y libdigest-crc-perl netcat-traditional zip

# For Yocto/Buildroot builds

sudo apt install -y \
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
        cmake file cpio bc libncurses-dev


# /wkdev-sdk/scripts/container-only/wkdev-setup-zed --yes
# /wkdev-sdk/scripts/container-only/wkdev-setup-vscode --yes --no-proprietary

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

chmod +x ~/Development/64/.wkdev-firstrun
cp ~/Development/64/.wkdev-firstrun ~/Development/32/.wkdev-firstrun
```

```
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 jmichaud
wkdev-create --name wkdev --create-home --home "/home/jmichaud/Development/64" --arch arm64 --tag 24.04
# chcon -Rt svirt_sandbox_file_t ~/wkdev-home # Fedora only
wkdev-enter --name wkdev
```

## Build WebKit/JSC

```
wkdev-enter # Or use the VSCode/zed terminal

# WebKit
build-webkit --debug --gtk --export-compile-commands --cmakeargs="-DUSE_LIBBACKTRACE=yes -DDEVELOPER_MODE=ON"

# JSCOnly with my helpers

source init-debug
rm -rf WebKitBuild

jscb

# JSCOnly system malloc
build-webkit --jsc-only --release --export-compile-commands --cmakeargs="-DUSE_LIBBACKTRACE=yes -DUSE_SYSTEM_MALLOC=yes -DDEVELOPER_MODE=ON"

# WPE debug build
clear; build-webkit --debug --wpe --no-fatal-warnings --32-bit --cmakeargs="-DUSE_LD_LLD=OFF -DENABLE_DEVELOPER_MODE=ON -DENABLE_WPE_1_1_API=OFF -DENABLE_WPE_PLATFORM=ON -DENABLE_WPE_QT_API=OFF -DENABLE_THUNDER=OFF -DUSE_LIBBACKTRACE=OFF -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file'" --no-unified-builds

# Tools work too:
python3 Tools/Scripts/dump-class-layout -t WebKitBuild/JSCOnly/Debug/lib/libJavaScriptCore.so JavaScriptCore JSC::JSCell
run-javascriptcore-tests --release --no-build --jsc-only --no-fail-fast --memory-limited

# Yocto (for embedded builds)
# https://github.com/justinmichaud/justinmichaud.github.io/wiki/Building-WPEWebKit-for-32%E2%80%90bit-Raspberry-Pi-3-(Yocto-Wayland)

cd ~/Development/Yocto/OpenSource
unset CC
unset CXX
unset LD_LIBRARY_PATH
Tools/Scripts/build-webkit --wpe --release --cross-target=rpi3-32bits-mesa --cmakeargs="-DENABLE_MINIBROWSER=ON -DENABLE_WPE_1_1_API=ON -DENABLE_WPE_PLATFORM=OFF -DDEVELOPER_MODE=ON"
Tools/CISupport/built-product-archive --platform=wpe --release --cross-target=rpi3-32bits-mesa archive
scp WebKitBuild/release.zip raspberrypi3:/WebKit/WebKit/WebKitBuild/release.zip

# Buildroot (Yocto is preferred)
# https://github.com/justinmichaud/justinmichaud.github.io/wiki/Building-WPEWebKit-for-32%E2%80%90bit-Raspberry-Pi-3-(Buildroot-DRM-config)
cd ~/Development/buildroot
echo "WPEWEBKIT_OVERRIDE_SRCDIR = /home/jmichaud/Development/Yocto/OpenSource" > local.mk
make raspberrypi3_wpe_2_46_cog_defconfig
make menuconfig
# Target packages → Libraries → Graphics -> select anything you neeed
# ex: gdb, wpe extra options -> reftracker, Target packages > Hardware handling > Firmware > Override firmware version for pi 3b+
make -j 8
```

# ARMv7 container
Use this container to build, but the regular armv7 container to run / edit. This is because the regular container doesn't seem to expose the right cpuinfo.

```
# Make the wkdev lxc container
sudo lxc-create --name wkdev32 --template download -- --dist ubuntu --release noble --arch armhf

sudo vi /var/lib/lxc/wkdev32/config

# Add this:
# Home
lxc.mount.entry = /home/jmichaud/Development/32 home/jmichaud none bind,create=dir
# For podman
lxc.apparmor.profile = unconfined
lxc.cgroup.devices.allow = a
lxc.cap.drop =
```

```
podman push ghcr.io/igalia/wkdev-sdk:24.04arm dir:/home/jmichaud/32/armimg
sudo lxc-start --name wkdev32 --daemon
sudo lxc-attach --name wkdev32
# sudo lxc-stop --name wkdev32
# sudo lxc-destroy --name wkdev32

# Inside lxc

rm -rf /root
ln -s /home/jmichaud /root
apt install -y podman runc

podman pull dir:/home/jmichaud/armimg
podman tag (image above) ghcr.io/igalia/wkdev-sdk:24.04arm
podman run -it  -v /home/jmichaud:/home/jmichaud:z ghcr.io/igalia/wkdev-sdk:24.04arm
# Inside podman

# from `id` on host
useradd jmichaud -u 1000 -d /home/jmichaud/ -o
apt install -y clang-19
sudo -i -u jmichaud /bin/bash
cd /home/jmichaud/Development/DebugVersion/OpenSource
# I got this from the wkdev container `env`
PKG_CONFIG_PATH=/jhbuild/install/lib/pkgconfig:/jhbuild/install/share/pkgconfig:/usr/local/lib/pkgconfig:/usr/local/share/pkgconfig:/usr/lib/x86_64-linux-gnu/pkgconfig:/usr/lib/pkgconfig:/usr/share/pkgconfig Tools/Scripts/build-webkit --wpe --debug --export-compile-commands --cmakeargs="-DUSE_LIBBACKTRACE=yes -DDEVELOPER_MODE=ON" --makeargs="-j40" --fuse-ld=mold
```

Then, follow the instructions above to make the podman 32-bit container:
```
wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/Development/32" --arch arm --tag 24.04arm
```

When running inside podman, you may need:
```
cat ~/.profile 
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1

WEBKIT_EXEC_PATH="/home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/bin" WEBKIT_INJECTED_BUNDLE_PATH="/home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/lib" WEBKIT_TOP_LEVEL="/home/jmichaud/Development/ReleaseVersion/OpenSource" COG_MODULEDIR="/home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/platform" /home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/launcher/cog https://browserbench.org
```
You may also need to disable the nvidia integration in wkdev-create.

# (NOT WORKING) Running armv7 container with lxc on ubuntu (thelio astra)

```
# TODO intel
-
# Nvidia
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get install -y nvidia-container-toolkit

sudo apt install libpam-cgfs lxc-utils lxcfs lxc-templates skopeo jq libnvidia-container-tools umoci

sudo tee /usr/share/lxc/config/common.conf.d/nvidia.conf <<< 'lxc.hook.mount = /usr/share/lxc/hooks/nvidia'
sudo chmod ugo+r /usr/share/lxc/config/common.conf.d/nvidia.conf

sudo curl -fsSL -o /usr/local/bin/generate-lxc-perms https://gist.githubusercontent.com/3XX0/ef77403389ffa1ca85d4625878706c7d/raw/4f0d2c02d82236f74cf668c42ee72ab06158d1d2/generate-lxc-perms.sh
sudo chmod ugo+rx /usr/local/bin/generate-lxc-perms
sudo curl -fsSL -o /usr/local/bin/generate-lxc-config https://gist.githubusercontent.com/3XX0/b3e2bd829d43104cd120f4258c4eeca9/raw/890dc720e1c3ad418f96ba8529eae028f01cc994/generate-lxc-config.sh
sudo chmod ugo+rx /usr/local/bin/generate-lxc-config

sudo generate-lxc-perms
generate-lxc-config
```

```
# NOT WORKING
# NVIDIA
# Allow cgroup access
# Compare to block and id numbers from `ls -l /dev/nvidia*` and `ls -al /dev/dri/card0`
lxc.cgroup.devices.allow = c 226:* rwm
lxc.cgroup.devices.allow = c 195:* rwm
lxc.cgroup.devices.allow = c 505:* rwm
lxc.cgroup.devices.allow = c 508:* rwm


# Pass through device files, compare with `ls -l /dev/nvidia*`
lxc.mount.entry = /dev/nvidia0 dev/nvidia0 none bind,optional,create=file
lxc.mount.entry = /dev/nvidiactl dev/nvidiactl none bind,optional,create=file
lxc.mount.entry = /dev/nvidia-uvm dev/nvidia-uvm none bind,optional,create=file
lxc.mount.entry = /dev/nvidia-modeset dev/nvidia-modeset none bind,optional,create=file
lxc.mount.entry = /dev/nvidia-uvm-tools dev/nvidia-uvm-tools none bind,optional,create=file

lxc.mount.entry = /dev/dri/card0 dev/dri/card0 none bind,optional,create=file,mode=0666
lxc.mount.entry = /dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file
```

```
# Usage:

```

In container:

```
# NOT WORKING
apt install nvidia-headless-no-dkms-565-server and nvidia-utils-565-server vulkan-tools
apt remove --purge nvidia-kernel-dkms nvidia-kernel-source
sudo tee /etc/modprobe.d/blacklist-nvidia.conf <<HERE
blacklist nvidia
blacklist nvidia_uvm
blacklist nvidia_modeset
blacklist nvidia_drm
HERE

# Test it
nvidia-smi
```