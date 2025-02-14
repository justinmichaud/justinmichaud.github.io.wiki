This my opinionated guide to setting up a WebKit dev container.

Inside ~/wkdev-home/Development, we have:
- DebugVersion/OpenSource (WebKit checkout)
- ReleaseVersion/OpenSource (WebKit checkout)
- Yocto/OpenSource (WebKit checkout)
- buildroot (From WPE project)
- wk-tools (my config repo, mostly for JSCOnly development)
- webkit-container-sdk

~/Development is a symlink to there.

```
# General config
cp -R ~/Development/wk-tools/configs/ssh/* ~/.ssh

# SSH key with security key
ssh-keygen -t ed25519-sk -C "jmichaud@igalia.com"

# Add to GitHub, GitLab, SSH remotes

mkdir ~/tmp
mkdir ~/wkdev-home
mkdir ~/wkdev-home/Development
mkdir ~/wkdev-home/tmp
sudo chmod 777 ~/wkdev-home
sudo chown -R jmichaud ~/wkdev-home
ln -s /home/jmichaud/wkdev-home/Development/ ~
mkdir ~/Development/DebugVersion
mkdir ~/Development/ReleaseVersion
mkdir ~/Development/Yocto

sudo apt install -y git

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

echo "source /home/jmichaud/Development/wk-tools/bashrc" >> ~/.bashrc
cp /home/jmichaud/Development/wk-tools/configs/.lldbinit ~/.lldbinit

cd ~/Development/DebugVersion && git clone git@github.com:WebKit/WebKit.git OpenSource && cd OpenSource && git remote add wpe git@github.com:WebPlatformForEmbedded/WPEWebKit.git && git remote add fork git@github.com:justinmichaud/WebKit.git && git remote add igalia ssh://git@gitlab.igalia.com:4429/teams/compilers/javascriptcore/web-kit.git && git fetch -a

cp -R ~/Development/DebugVersion/OpenSource ~/ReleaseVersion
cp -R ~/Development/DebugVersion/OpenSource ~/Yocto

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
tee ~/wkdev-home/.wkdev-firstrun << HERE
#!/bin/bash
echo "source ~/Development/wk-tools/bashrc" >> ~/.bashrc
echo "command script import ~/Development/DebugVersion/OpenSource/Tools/lldb/lldb_webkit.py" >> ~/.lldbinit
echo "command script import ~/Development/wk-tools/lldbinit.py" >> ~/.lldbinit

git config --global user.name "Justin Michaud"
git config --global user.email "jmichaud@igalia.com"

cp -r /host/home/jmichaud/.ssh ~/.ssh

sudo apt install -y libdigest-crc-perl netcat-traditional

/wkdev-sdk/scripts/container-only/wkdev-setup-zed --yes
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

chmod +x ~/wkdev-home/.wkdev-firstrun
```

```
wkdev-create --name wkdev --create-home --home "/home/jmichaud/wkdev-home/"
# chcon -Rt svirt_sandbox_file_t ~/wkdev-home # Fedora only
wkdev-enter --name wkdev
```

## Build WebKit/JSC

```
wkdev-enter # Or use the VSCode/zed terminal

# WebKit
build-webkit --debug --gtk --export-compile-commands

# JSCOnly with my helpers

source init-debug
rm -rf WebKitBuild

jscb

# Tools work too:
python3 Tools/Scripts/dump-class-layout -t WebKitBuild/JSCOnly/Debug/lib/libJavaScriptCore.so JavaScriptCore JSC::JSCell
```