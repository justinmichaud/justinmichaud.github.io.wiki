```
git clone git@github.com:torvalds/linux.git
cd linux/
git checkout v6.12
sudo apt install python3-pip flake8 pylint cargo rustc qemu-system-aarch64 libssl-dev

vng --clean
make menuconfig
vng --build
```