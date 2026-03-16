Tested: System76 thelio astra, nvidia proprietary drivers (FOSS doesn't work), debian, gnome, wayland:
```
Debian 6.12.73-1 (2026-02-17) aarch64
```

Required modifying /lib/udev/rules.d/61-gdm.rules and /etc/gdm3/daemon.conf, plus boot CMDLINE to turn on wayland. Check out instructions for that separately, hopefully that will be fixed.

WebKit container sdk (the last working armv7 image):
```
podman image tag 9b9656f5a3cb ghcr.io/igalia/wkdev-sdk:latest
wkdev-create --name wkdev32 --create-home --home "/home/jmichaud/Development/32" --arch arm --no-pull
```

Profile (software rendering):

```
jmichaud@wkdev32:~$ cat ~/.profile 
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
export LIBGL_ALWAYS_SOFTWARE=1
export QT_XCB_FORCE_SOFTWARE_OPENGL=1

```

Instructions:

```
git checkout wpe-2.38
rm -rf /home/jmichaud/Development/ReleaseVersion/OpenSource/Tools/Scripts/libraries
rm -rf WebKitBuild
git checkout .
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11 python3.11-venv python3.11-dev
cd $HOME && python3.11 -m venv myenv && source myenv/bin/activate
source init-release
export PKG_CONFIG_PATH=$PWD/WebKitBuild/Release:$PKG_CONFIG_PATH

clear; CC=clang CXX=clang++ linux32 Tools/Scripts/build-webkit --wpe --release --no-fatal-warnings --cmakeargs="-DENABLE_INTROSPECTION=OFF -DENABLE_ACCELERATED_2D_CANVAS=OFF -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer -gline-tables-only' -DUSE_LD_LLD=OFF

Tools/Scripts/run-minibrowser --wpe -- --platform=wl https://youtube.com
```