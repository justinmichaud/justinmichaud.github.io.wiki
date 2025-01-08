# Intro

Opinionated guide to setting up Fedora Silverblue with clangd and vscodium, for WebKit development.

Tested:
- x86_64

Untested:
- Arm64

### Separate dev partition

I have an lvm luks-encrypted volume on a separate ssd for my development partition. My main installation is also encrypted using the default drive layout. Both encryption keys are stored on my yubikey, configured to enter the password with a long-press.

This allows me to separate my development checkouts from my host system.

We make ~/wkdev-home, the container home folder. Inside it, we mount the Development partition.

Inside ~/wkdev-home/Development, we have:
- DebugVersion/OpenSource (WebKit checkout)
- ReleaseVersion/OpenSource
- wk-tools (my config repo: https://github.com/justinmichaud/wk-tools/)
- webkit-container-sdk (https://github.com/Igalia/webkit-container-sdk)

```
sudo cryptsetup luksDump /dev/nvme0n1p3
```

```
$ sudo cat /etc/crypttab
...
Development /dev/nvme0n1p3
```

reboot

```
mkdir ~/tmp
mkdir ~/wkdev-home
mkdir ~/wkdev-home/Development

# You can skip this lvm stuff if you use a btrfs volume instead of an lvm volume
sudo pvscan --devices /dev/mapper/Development
sudo lvmdevices --adddev /dev/mapper/Development
sudo lvmdiskscan
sudo vgscan
sudo vgchange -ay data # should match the volume group name
```

```
/var/home/jmichaud$ cat /etc/fstab
...
/dev/data/Data /var/home/jmichaud/wkdev-home/Development btrfs defaults 0 0
```

For a btrfs volume, use this instead (untested):
```
UUID=<FILL IN from cryptsetup luksDump> /var/home/jmichaud/wkdev-home/Development   btrfs   subvol=development,compress=zstd:1,x-systemd.device-timeout=0 0 0
```

reboot

## WebKit container
wk-tools: https://github.com/justinmichaud/wk-tools/
```
~/.bashrc:

source ~/Development/wk-tools/bashrc

~/.lldbinit:

command script import ~/Development/DebugVersion/OpenSource/Tools/lldb/lldb_webkit.py
command script import ~/Development/wk-tools/lldbinit.py

```

```
sudo chmod 777 ~/wkdev-home
sudo chown -R jmichaud ~/wkdev-home
ln -s /home/jmichaud/wkdev-home/Development/ ~

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"
cd ~/Development
git clone https://github.com/Igalia/webkit-container-sdk
cd ~/Development/webkit-container-sdk/

wkdev-create --name wkdev --create-home --home "/home/jmichaud/wkdev-home/"
# TODO: is this needed?
chcon -Rt svirt_sandbox_file_t ~/wkdev-home
```

### Troubleshooting fstab
I messed up the SELinux labels when modifying the fstab entries, and needed to do the following to fix them. Note that this is a pretty dangerous command for silverblue.
```
sudo restorecon -Rv /etc
```

## Installing VSCodium inside the container

```
wkdev-enter

(edit ~/.bashrc, ~/.lldbinit, git config like above)
# add ubuntu repo: https://vscodium.com/
sudo apt update && sudo apt install codium
cp /usr/share/applications/codium.desktop ~
cp /usr/share/pixmaps/vscodium.png ~ 

# On host:
mkdir -p  ~/.local/share/applications
mkdir -p  ~/.local/share/icons
cp ~/wkdev-home/codium.desktop  ~/.local/share/applications/codium.desktop
cp ~/wkdev-home/vscodium.png  ~/.local/share/icons

# copy the file, but change exec to: Exec=bash -c "wkdev enter -I -e -- codium %F"
```

VSCode config settings to change:
- Install clangd plugin
```
clangd: -header-insertion=never
Terminal: scrollback, allow-chords
Whitespace: trailing

{
    "workbench.colorTheme": "Visual Studio Light",
    "clangd.arguments": [
        "-header-insertion=never"
    ],
    "security.workspace.trust.untrustedFiles": "open",
    "vim.useCtrlKeys": false,
    "window.menuBarVisibility": "toggle",
    "editor.renderWhitespace": "trailing",
    "editor.experimentalWhitespaceRendering": "off",
    "workbench.colorCustomizations": {
    "editorWhitespace.foreground": "#FF0000", 
    "editorWhitespace.background": "#FF0000"
},
"diffEditor.maxComputationTime": 0,
"sync.gist": "0f31e19fcd459e25cd9ee04284d2f2a0",
"editor.minimap.enabled": false,
"terminal.integrated.allowChords": false,
"editor.accessibilitySupport": "off",
"workbench.startupEditor": "none",
"terminal.integrated.cursorStyle": "line",
"terminal.integrated.localEchoLatencyThreshold": 0,
"terminal.integrated.localEchoEnabled": "on",
"workbench.activityBar.location": "bottom",
"terminal.integrated.scrollback": 100000,
"editor.fontSize": 18,
"debug.console.fontSize": 0,
"terminal.integrated.fontSize": 16
}
```

Then, prepare for building WebKit / JSC:
```
build-webkit --debug --gtk --export-compile-commands

source init-debug
rm -rf WebKitBuild
sudo apt install libdigest-crc-perl
# Optional, for KDE
sudo apt install kwallet-cli
jscb
```

### TODO

- Add this to install script

Clang (to get lldb python scripts working):
```
sudo apt install lsb-release wget software-properties-common gnupg
wget -O - https://apt.llvm.org/llvm.sh
sudo llvm.sh 19
sudo ln -s /usr/lib/llvm-19/lib/liblldb.so.1 /usr/lib/llvm-19/lib/liblldb.so
PYTHONPATH=/usr/lib/llvm-19/lib/python3.12/site-packages/ python3 Tools/Scripts/dump-class-layout -t WebKitBuild/JSCOnly/Debug/lib/libJavaScriptCore.so JavaScriptCore JSC::JSCell
```
