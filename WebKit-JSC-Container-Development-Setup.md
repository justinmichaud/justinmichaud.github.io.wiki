This my opinionated guide to setting up a WebKit dev container.

Inside ~/Development, we have:
```
- 64/Development/
-- DebugVersion/OpenSource (WebKit checkout)
-- ReleaseVersion/OpenSource (WebKit checkout)
-- Yocto/OpenSource (WebKit checkout)
-- buildroot (From WPE project)
- 32/Development/
-- ^ same
```

```
# usb sd card issues, thelio astra
sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="[^"]*/& usbcore.autosuspend=-1 usbcore.quirks=058f:6362:k/' /etc/default/grub
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
sudo update-grub

# General config
cp -R ~/Development/wk-tools/configs/ssh/* ~/.ssh

# SSH key with security key
ssh-keygen -t ed25519-sk -C "jmichaud@igalia.com"

# Add to GitHub, GitLab, SSH remotes

mkdir ~/tmp
sudo chmod 777 ~/Development
sudo chown -R jmichaud ~/Development
mkdir ~/Development/DebugVersion
mkdir ~/Development/ReleaseVersion
mkdir ~/Development/64
mkdir ~/Development/64/Development
mkdir ~/Development/64/Development/DebugVersion
mkdir ~/Development/64/Development/ReleaseVersion
mkdir ~/Development/64/Development/Yocto
mkdir ~/Development/32/
mkdir ~/Development/32/Development
mkdir ~/Development/32/Development/DebugVersion
mkdir ~/Development/32/Development/ReleaseVersion

sudo apt install -y git

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"
git config --global core.excludesFile '~/.gitignore'

echo ".idea" > ~/.gitignore
echo ".cache" >> ~/.gitignore

echo "source ~/Development/wk-tools/bashrc" >> ~/.bashrc
echo "source ~/Development/wk-tools/bashrc" >> ~/.bash_profile
echo "source ~/Development/wk-tools/bashrc" >> ~/.zshrc
echo "source ~/Development/wk-tools/bashrc" >> ~/.zsh_profile
echo "source /home/jmichaud/Development/webkit-container-sdk/register-sdk-on-host.sh" >> ~/.zsh_profile
cp /home/jmichaud/Development/wk-tools/configs/.lldbinit ~/.lldbinit

rm -rf ~/.config/helix
ln -s ~/Development/wk-tools/helix/ ~/.config/helix

rm -rf ~/.config/kitty/
ln -s ~/Development/wk-tools/kitty/ ~/.config/kitty

rm -rf ~/hx-open.sh
ln -s ~/Development/wk-tools/helix/hx-open.sh ~/hx-open.sh

cd ~/Development/DebugVersion && git clone git@github.com:WebKit/WebKit.git OpenSource && cd OpenSource && git remote add wpe git@github.com:WebPlatformForEmbedded/WPEWebKit.git && git remote add fork git@github.com:justinmichaud/WebKit.git && git remote add igalia ssh://git@gitlab.igalia.com:4429/teams/compilers/javascriptcore/web-kit.git && git remote add forkwpe git@github.com:justinmichaud/WPEWebKit.git && git fetch -a

cp -R ~/Development/DebugVersion/OpenSource ~/Development/ReleaseVersion
cp -R ~/Development/DebugVersion/OpenSource ~/Development/64/Development/Yocto
cp -R ~/Development/DebugVersion/OpenSource ~/Development/64/Development/DebugVersion
cp -R ~/Development/DebugVersion/OpenSource ~/Development/64/Development/ReleaseVersion
cp -R ~/Development/DebugVersion/OpenSource ~/Development/32/Development/DebugVersion
cp -R ~/Development/DebugVersion/OpenSource ~/Development/32/Development/ReleaseVersion

cd ~/Development && git clone git@github.com:Igalia/webkit-container-sdk.git && cd webkit-container-sdk && git remote add fork git@github.com:justinmichaud/webkit-container-sdk.git && git fetch -a && git checkout justin-workstation
cd ~/Development && git clone git@github.com:justinmichaud/wk-tools.git
cd ~/Development && git clone git@github.com:ianlancetaylor/libbacktrace.git && cd libbacktrace && ./configure && make && sudo make install
cd ~/Development/64/Development && git clone git@github.com:WebPlatformForEmbedded/buildroot.git && cd buildroot && git remote add fork git@github.com:justinmichaud/buildroot.git && git fetch -a

# Gnome settings
cd ~/Development/wk-tools/gnome-config/ && ./gnome.sh

# Sway settings
mkdir -p ~/.config/sway/
echo "include ~/Development/wk-tools/sway/config" > ~/.config/sway/config 

# Set up apps and other settings (fedora silverblue only)
cd ~/Development/wk-tools/gnome-config/ && ./apps.sh

rm -rf /home/jmichaud/.zed*
rm -rf /home/jmichaud/.config/zed
mkdir -p /home/jmichaud/.config/zed/
ln -sf /home/jmichaud/Development/wk-tools/configs/zed/settings.json /home/jmichaud/.config/zed/settings.json
ln -sf /home/jmichaud/Development/wk-tools/configs/zed/keymap.json /home/jmichaud/.config/zed/keymap.json

```


## WebKit container with VSCode, Zed or helix
```
tee ~/Development/64/.wkdev-firstrun << 'HERE'
#!/bin/bash
sudo chown -R jmichaud /home/jmichaud/
rm ~/.bashrc
echo "source /host/home/jmichaud/Development/wk-tools/bashrc" >> /home/jmichaud/.bashrc
echo "export PS1=\"($(getconf LONG_BIT)-bit)\${PS1}\"" >> /home/jmichaud/.bashrc
rm /home/jmichaud/.lldbinit
echo "command script import /host/home/jmichaud/Development/DebugVersion/OpenSource/Tools/lldb/lldb_webkit.py" >> /home/jmichaud/.lldbinit
echo "command script import /host/home/jmichaud/Development/wk-tools/lldbinit.py" >> /home/jmichaud/.lldbinit
echo "settings set plugin.jit-loader.gdb.enable on" >> /home/jmichaud/.lldbinit
echo "settings set target.process.follow-fork-mode child" >> /home/jmichaud/.lldbinit

rustup component add rust-analyzer

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

rm -rf /home/jmichaud/.ssh
cp -r /host/home/jmichaud/.ssh /home/jmichaud/

rm -rf ~/.config/helix
ln -s ~/Development/wk-tools/helix/ ~/.config/helix

wget https://github.com/helix-editor/helix/releases/download/25.07/helix-25.07-aarch64-linux.tar.xz
tar -xvf helix-*.tar.xz
sudo mv helix-*/hx /bin
mv helix-*/runtime ~/.config/helix/runtime
chmod +x /bin/hx
rm -rf helix-*
sudo cp ~/Development/helix/target/release/hx /bin

rm -rf ~/.config/kitty/
ln -s ~/Development/wk-tools/kitty/ ~/.config/kitty

rm -rf ~/hx-open.sh
ln -s ~/Development/wk-tools/helix/hx-open.sh ~/hx-open.sh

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
        cmake file cpio bc libncurses-dev mold clang lldb clangd \
        cargo \
        libdigest-crc-perl netcat-traditional zip ruby \
lsb-release wget software-properties-common gnupg

rm -rf /home/jmichaud/.vscode*
rm -rf /home/jmichaud/.zed*
rm -rf /home/jmichaud/.config
# /wkdev-sdk/scripts/container-only/wkdev-setup-vscode --yes --no-proprietary

cd ~/Development/libbacktrace && ./configure && make && sudo make install
cd ~

sudo apt install -y openssh-server
echo "Port 22$(getconf LONG_BIT)" | sudo tee -a /etc/ssh/sshd_config
echo "PasswordAuthentication no" | sudo tee -a /etc/ssh/sshd_config
echo "PubkeyAuthentication yes" | sudo tee -a /etc/ssh/sshd_config

unlink /home/jmichaud/Development/webkit-container-sdk || true
unlink /home/jmichaud/Development/wk-tools || true
ln -sf /host/home/jmichaud/Development/webkit-container-sdk /home/jmichaud/Development/webkit-container-sdk
ln -sf /host/home/jmichaud/Development/wk-tools /home/jmichaud/Development/wk-tools

mkdir -p /home/jmichaud/.config/zed/
ln -sf /host/home/jmichaud/Development/wk-tools/configs/zed/settings.json /home/jmichaud/.config/zed/settings.json
ln -sf /host/home/jmichaud/Development/wk-tools/configs/zed/keymap.json /home/jmichaud/.config/zed/keymap.json

sudo apt remove clang* -y; sudo apt autoremove -y; wget https://apt.llvm.org/llvm.sh; chmod +x llvm.sh; sudo ./llvm.sh 18; rm llvm.sh

rustup component add rust-analyzer

HERE

chmod +x ~/Development/64/.wkdev-firstrun
cp ~/Development/64/.wkdev-firstrun ~/Development/32/.wkdev-firstrun
```

```
wkdev-create --name wkdev64 --create-home --home "/home/jmichaud/Development/64" --arch arm64
wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/Development/32" --arch arm --tag 24.04_arm32
# chcon -Rt svirt_sandbox_file_t ~/wkdev-home # Fedora only
# sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 jmichaud
rm ~/.ssh/known_hosts
wkdev-enter --name wkdev64 --exec -- sudo service ssh start
wkdev-enter --name wkdev32 --exec -- sudo service ssh start
ssh workstation64
ssh workstation32
```

## Build WebKit/JSC

```
wkdev-enter # Or use the VSCode/zed terminal

# WebKit
build-webkit --debug --gtk --export-compile-commands --cmakeargs="-DUSE_LIBBACKTRACE=yes -DDEVELOPER_MODE=ON"

# WebKit rel + asan on shared env
CMAKE_BUILD_PARALLEL_LEVEL=40 CC=clang-19 CXX=clang++-19 nice ./Tools/Scripts/build-webkit --release --gtk --asan --export-compile-commands --cmakeargs="-DCMAKE_BUILD_TYPE=RelWithDebInfo -DUSE_LIBBACKTRACE=OFF -DDEVELOPER_MODE=ON -DUSE_VULKAN=OFF -DENABLE_THUNDER=OFF -DCMAKE_CXX_FLAGS=-stdlib=libc++ -DCMAKE_EXE_LINKER_FLAGS=-stdlib=libc++ -DCMAKE_SHARED_LINKER_FLAGS=-stdlib=libc++ -DCMAKE_MODULE_LINKER_FLAGS=-stdlib=libc++ " --no-fatal-warnings --makeargs="-j40"

# Layout test
./Tools/Scripts/run-webkit-tests --release --gtk --no-build LayoutTests/fast/images/bmp-rle*

# Layout test gdb
WEBKIT_PAUSE_WEB_PROCESS_ON_LAUNCH=1 ./Tools/Scripts/run-webkit-tests --release --gtk --no-build LayoutTests/fast/images/bmp-rle* --no-timeout --child-processes=1 --debug-rwt-logging
gdb -p $(pgrep -f WebKitWebProcess)

# Production Build

rm compile_commands.json; rm ../compile_commands.json; rm -rf WebKitBuild; rm -rf ../WebKitBuild; git clean -fd
mkdir WebKitBuild; cd WebKitBuild

CC=clang-18 CXX=clang++-18 cmake -DPORT=GTK -DCMAKE_BUILD_TYPE=Release -GNinja -DDEVELOPER_MODE=ON -DDEVELOPER_MODE_FATAL_WARNINGS=OFF -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only' -DUSE_LD_LLD=OFF ..

CC=clang-18 CXX=clang++-18 linux32 cmake -DPORT=GTK -DCMAKE_BUILD_TYPE=Release -GNinja -DDEVELOPER_MODE=ON -DDEVELOPER_MODE_FATAL_WARNINGS=OFF -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -mthumb -march=armv7-a+fp -fno-omit-frame-pointer -gline-tables-only' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -mthumb -march=armv7-a+fp -fno-omit-frame-pointer -gline-tables-only' -DUSE_LD_LLD=OFF -DFORCE_32BIT=ON -DCMAKE_PREFIX_PATH="/usr" -DCMAKE_LIBRARY_ARCHITECTURE=armv7-a+fp ..

cd ~/Development/ReleaseVersion/OpenSource/WebKitBuild/ && ninja -j 60 && cd ..

# JSCOnly with my helpers

source init-debug
rm -rf WebKitBuild

jscb

# JSCOnly system malloc
build-webkit --jsc-only --release --export-compile-commands --cmakeargs="-DUSE_LIBBACKTRACE=yes -DUSE_SYSTEM_MALLOC=yes -DDEVELOPER_MODE=ON"

# WPE debug build
clear; linux32 build-webkit --debug --wpe --no-fatal-warnings --32-bit --cmakeargs="-DUSE_LD_LLD=OFF -DENABLE_DEVELOPER_MODE=ON -DENABLE_WPE_1_1_API=OFF -DENABLE_WPE_PLATFORM=ON -DENABLE_WPE_QT_API=OFF -DENABLE_THUNDER=OFF -DUSE_LIBBACKTRACE=OFF -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file' -DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=gold" --no-unified-builds

# Use linux32 command if stuff seems like it doesn't work correctly (eg: run-jsc-stress-tests)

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

# ARMv7 Container SDK (building locally)
I have instructions on the workstation setup page on how to build this image locally, but it should automatically work.

```
# Moving the image if required
podman push ghcr.io/igalia/wkdev-sdk:24.04arm dir:/home/jmichaud/32/armimg
podman pull dir:/home/jmichaud/armimg
podman tag (image above) ghcr.io/igalia/wkdev-sdk:24.04arm
```

Then, follow the instructions above to make the podman 32-bit container:
```
wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/Development/32" --arch arm --tag 24.04arm
```

Add the --32-bit option when running build-webkit.

When running cog inside podman, you may need:
```
cat ~/.profile 
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1
export LD_LIBRARY_PATH=/usr/lib/arm-linux-gnueabihf:$LD_LIBRARY_PATH

WEBKIT_EXEC_PATH="/home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/bin" WEBKIT_INJECTED_BUNDLE_PATH="/home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/lib" WEBKIT_TOP_LEVEL="/home/jmichaud/Development/ReleaseVersion/OpenSource" COG_MODULEDIR="/home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/platform" /home/jmichaud/Development/ReleaseVersion/OpenSource/WebKitBuild/WPE/Release/Tools/cog-prefix/src/cog-build/launcher/cog https://browserbench.org
```
You may also need to disable the nvidia integration in wkdev-create.


# Running out of memory

If you run out of memory using build-webkit, try setting the environment variable `CMAKE_BUILD_PARALLEL_LEVEL=50` or `NUMBER_OF_PROCESSORS=50` to a lower number.