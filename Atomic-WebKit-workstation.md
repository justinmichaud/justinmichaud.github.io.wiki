# Intro

My workstation is running Fedora Silverblue, with the following configuration:

### Separate dev partition

I have an lvm luks-encrypted volume on a separate ssd for my development partition. This allows me to separate my development checkouts / containers from my host system.

```
sudo cryptsetup luksDump /dev/nvme0n1p3
sudo dd if=/dev/random bs=32 count=1 of=/root/wklukskey
sudo cryptsetup luksAddKey /dev/nvme0n1p3 /root/wklukskey
```

```
jmichaud@justin-darter-pro:/var/home/jmichaud$ sudo cat /etc/crypttab
...
Development /dev/nvme0n1p3 /root/wklukskey
```

```
sudo pvscan --devices /dev/mapper/Development
sudo lvmdevices --adddev /dev/mapper/Development
sudo lvmdiskscan
sudo vgscan
sudo vgchange -ay data # should match the volume name
```

```
/var/home/jmichaud$ cat /etc/fstab
...
/dev/data/Data /var/home/jmichaud/WebKit btrfs defaults 0 0
```

## WebKit container
```
cd ~/WebKit/webkit-container-sdk/
```