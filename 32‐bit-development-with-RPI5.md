# Hardware

3073 | Raspberry Pi 45W USB-C Power Supply - White | 1
-- | -- | --
1602-1 | Raspberry Pi NVMe SSD - 512GB | 1
374-1 | Raspberry Pi Active Cooler | 1
3054 | Mini-Computer Kit for Raspberry Pi 5, Aluminum Alloy Case, PCIe to M.2 interface, BOX-C | 1
9036-Pi5-16GB | Raspberry Pi 5/16GB | 1

# Distro

rpi os 32-bit

```
sudo apt install -y sway-config-upstream
```

# Cross-compile JSC

```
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

linux32 perl Tools/Scripts/build-jsc --32-bit --cmakeargs="-DUSE_LIBBACKTRACE=OFF -DDEVELOPER_MODE=ON -DENABLE_OFFLINE_ASM_ALT_ENTRY=1 -DCMAKE_CXX_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer' -DCMAKE_C_FLAGS='-fuse-ld=gold -Wl,--no-map-whole-files -Wl,--no-keep-memory -Wl,--no-keep-files-mapped -Wl,--no-mmap-output-file -fno-omit-frame-pointer' -DUSE_LD_LLD=OFF" --debug --jsc-only --export-compile-commands
```

# Cross-compile WebKit

TODO