This is only for the case when you can't use the WebKit container SDK. That should always be preferred.

Remember your UID:
```
id -u
```


```
sudo podman run --pids-limit -1 -ti --rm -v ~/Development/cache/yocto:/root/.cache/yocto:z -v ~/Development/Yocto/:/root/Yocto:z -v ~/Development/yoctobashrc:/root/.bashrc:z mcr.microsoft.com/devcontainers/base:ubuntu-22.04 /bin/bash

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

useradd user -u ${PUT UID HERE} -d /root && chown -R user /root && sudo -i -u user /bin/bash

cd /root/Yocto/OpenSource/
rm -rf WebKitBuild
Tools/Scripts/build-webkit --wpe --release --cross-target=rpi3-32bits-mesa --cmakeargs="-DENABLE_MINIBROWSER=ON -DENABLE_WPE_1_1_API=OFF -DENABLE_WPE_PLATFORM=ON"
```