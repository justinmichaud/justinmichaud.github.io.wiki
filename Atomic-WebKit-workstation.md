# Intro

Opinionated guide to setting up Fedora Silverblue with clangd and vscodium, for WebKit development.

Tested:
- x86_64

Untested:
- Arm64

### Separate dev partition

I have an lvm luks-encrypted volume on a separate ssd for my development partition. This allows me to separate my development checkouts / containers from my host system.

We make ~/wkdev-home, the container home folder. Inside it, we mount the dev partition.

Inside ~/wkdev-home/Development, we have:
- DebugVersion/OpenSource (WebKit checkout)
- ReleaseVersion/OpenSource
- wk-tools (my config repo: https://github.com/justinmichaud/wk-tools/)
- webkit-container-sdk (https://github.com/Igalia/webkit-container-sdk)

```
sudo cryptsetup luksDump /dev/nvme0n1p3
sudo dd if=/dev/random bs=32 count=1 of=/root/wklukskey
sudo cryptsetup luksAddKey /dev/nvme0n1p3 /root/wklukskey
```

```
$ sudo cat /etc/crypttab
...
Development /dev/nvme0n1p3 /var/roothome/wklukskey
```

reboot

```
mkdir ~/wkdev-home
mkdir ~/wkdev-home/Development
sudo pvscan --devices /dev/mapper/Development
sudo lvmdevices --adddev /dev/mapper/Development
sudo lvmdiskscan
sudo vgscan
sudo vgchange -ay data # should match the volume name
```

```
/var/home/jmichaud$ cat /etc/fstab
...
/dev/data/Data /var/home/jmichaud/wkdev-home/Development btrfs defaults 0 0
```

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
sudo chown jmichaud ~/wkdev-home/Development/
sudo ln -s ~/wkdev-home/Development/ ~

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"
cd ~/Development
git clone https://github.com/Igalia/webkit-container-sdk
cd ~/Development/webkit-container-sdk/

wkdev-create --name wkdev --create-home --home "~/wkdev-home/"
```

### Troubleshooting fstab
I messed up the fstab entries, and needed to do the following to fix them:
```
sudo restorecon -Rv /etc
```

## Installing VSCodium

```
VSCode:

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