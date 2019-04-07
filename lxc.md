# LXC at openwrt x86_64 machines

```
nano /etc/config/fstab
config mount 'lxc'
        option target '/srv/lxc'
        option uuid '68706ead-a626-4209-b3d0-1187b835f803'
        option fstype 'btrfs'
	option btrfs_raid '1'
	option options 'subvol=/containers,noatime,nodiratime,noacl,nossd'
#        option options 'subvol=/containers,noatime,nodiratime,noacl,degraded,nossd,device=/dev/sda,device=/dev/sdb,device=/dev/sdc,device=/dev/sdd' 
        option enabled '1'
```

```
lxc-create --bdev btrfs --name pocketmine -t alpine -- --release edge
lxc-start -n pocketmine
lxc-attach -n pocketmine
lxc-stop -n pocketmine

```
config file
```
lxc.include = /usr/share/lxc/config/alpine.common.conf
lxc.arch = linux64

# Container specific configuration
lxc.rootfs.path = btrfs:/srv/lxc/pocketmine/rootfs
#lxc.rootfs.path = overlayfs:/lower:/upper # specifies that the rootfs should be an overlay with /upper being mounted read-write over a read-only mount of /lower

lxc.uts.name = pocketmine

# Network configuration
lxc.net.0.type = veth
lxc.net.0.link = br-lan
lxc.net.0.flags = up
lxc.net.0.hwaddr = 7e:db:33:20:f9:31

# Log Level
# 0 = trace, 1 = debug, 2 = info, 3 = notice, 4 = warn, 5 = error, 6 = critical, 7 = alert, and 8 = fatal
lxc.log.level = 1
#lxc.log.file = /root/build-lxc.log
```


```
LXC_CACHE_PATH=/srv/lxc/cache lxc-create --bdev btrfs --name build -t debian -- -r buster -a amd64
chroot /srv/lxc/build/rootfs bash

apt-get remove --purge --auto-remove systemd
apt-get install sysvinit-core sysvinit-utils
apt-get purge systemd*
echo -e 'Package: *systemd*\nPin: release *\nPin-Priority: -1\n' > /etc/apt/preferences.d/systemd
echo -e 'Package: libsystemd0\nPin: version *\nPin-Priority: 500\n' >> /etc/apt/preferences.d/nosystemd
rm /etc/systemd/system/default.target
ln -s /dev/null /etc/systemd/system/udev.service
ln -s /dev/null /etc/systemd/system/systemd-udevd.service
ln -s /lib/systemd/system/multi-user.target /etc/systemd/system/default.target

```

config file
```
lxc.net.0.hwaddr = 00:16:3e:d2:21:44
lxc.net.0.type = veth
lxc.net.0.link = br-lan
lxc.net.0.flags = up

lxc.rootfs.path = btrfs:/srv/lxc/build/rootfs

# Common configuration
lxc.include = /usr/share/lxc/config/debian.common.conf

# Container specific configuration
lxc.tty.max = 4
lxc.uts.name = build
lxc.arch = amd64
lxc.pty.max = 1024
```

Start and connect into lxc container

```
lxc-start --name build
lxc-attach --name build
lxc-console --name build
lxc-stop -n build
```
