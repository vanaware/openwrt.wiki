# Making TL-MR3420 extroot

link : https://openwrt.org/docs/guide-user/additional-software/extroot_configuration    
On an Debian Machine execute the following commands to prepare an usb pendrive with f2fs filesystem

 ```Bash
 sudo apt install f2fs-tools
 ```



### Make pendrive at /dev/sdg an f2fs filesystem
```Bash
# erase partition table
sudo dd if=/dev/zero of=/dev/sdg bs=1M count=1

# sdg1 is 'swap'
# sdg2 is 'root'
sudo fdisk /dev/sdg <<EOF
o
n
p
1

+64M
n
p
2


t
1
82
w
EOF

sudo mkswap -L swap /dev/sdg1
sudo mkfs.f2fs -l root /dev/sdg2

sudo blkid /dev/sdg*

/dev/sdg: PTUUID="dd827163" PTTYPE="dos"
/dev/sdg1: LABEL="swap" UUID="4a89bbb5-4c12-4da3-88ef-8d501ea9ce1c" TYPE="swap" PARTUUID="dd827163-01"
/dev/sdg2: LABEL="root" UUID="4119ff2c-0a95-4e65-996b-6fdcdb9ccb49" TYPE="f2fs" PARTUUID="dd827163-02"


sudo mkdir -p /mnt/usb/
sudo mount /dev/sdg2 /mnt/usb
sudo mkdir -p /mnt/usb/upper/etc/
sudo tee /mnt/usb/upper/etc/rc.local <<EOF
/root/autoprovision-stage2.sh
exit 0
EOF
umount /mnt/usb
sudo cp /var/lib/lxc/openwrt/rootfs/root/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin
sudo chmod 777 ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin
```

### Transfer files to upgrade openwrt for f2fs filesystem
```Bash
cat ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin | pv -b | nc -l -p 3333
ssh root@192.168.1.2
nc 192.168.1.35 3333 > /tmp/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin

# or with scp
scp ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin root@192.168.1.2:/tmp
ssh root@192.168.1.2
ls /tmp
sysupgrade -d 5 -v /tmp/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin  

# or with factory.bin
sudo scp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/ar71xx/generic/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-squashfs-factory.bin root@192.168.1.1:/mnt/data/factory.bin
mtd -r write /mnt/data/factory.bin firmware
```

### Enter into openwrt and force extroot with f2fs filesystem
```Bash
#mkdir -p /mnt/extroot/
#mount -t f2fs /dev/sda2 /mnt/extroot
uci set fstab.@global[0].delay_root='15'
uci set fstab.@global[0].anon_swap='0'
uci set fstab.@global[0].anon_mount='0'
uci set fstab.@global[0].auto_swap='0'
uci set fstab.@global[0].auto_mount='0'
uci set fstab.@global[0].check_fs='0'
# Make swap
uci get fstab.diskswap && uci delete fstab.diskswap
uci set fstab.diskswap=swap
uci set fstab.diskswap.device="/dev/sda1"
uci set fstab.diskswap.enabled='1'
# Make jffs2 boot acessible
mkdir /overlay-boot
uci get fstab.jffs2 && uci delete fstab.jffs2
uci set fstab.jffs2=mount
uci set fstab.jffs2.target='/overlay-boot'
uci set fstab.jffs2.fstype='jffs2'
uci set fstab.jffs2.device='/dev/mtdblock3'
uci set fstab.jffs2.options='rw,sync'
uci set fstab.jffs2.enabled='1'
# Make usb rootfs
uci get fstab.rootfs && uci delete fstab.rootfs
uci set fstab.rootfs=mount
uci set fstab.rootfs.target='/'
uci set fstab.rootfs.fstype='f2fs'
uci set fstab.rootfs.device="/dev/sda2"
uci set fstab.rootfs.options='rw,noatime,sync,background_gc=sync,nouser_xattr,fastboot'
uci set fstab.rootfs.enabled='1'
uci get fstab.overlay && uci set fstab.overlay.enabled='0'
uci commit fstab
#mkdir -p /tmp/introot
#mount --bind / /tmp/introot
#tar -C /tmp/introot -cvf - . | tar -C /mnt/extroot -xf -
#umount /tmp/introot
#mkdir -p /mnt/extroot/etc/
#cat >/mnt/extroot/etc/rc.local <<EOF
#/root/autoprovision-stage2.sh
#exit 0
#EOF
#umount /mnt/extroot
sync
reboot
```

### Using rootfs.tar.gz
```Bash
#sudo mount -t btrfs -o subvol=/rootfs /dev/sdg /mnt/usb
sudo mount -t f2fs /dev/sdg2 /mnt/usb
sudo tar -xvf ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-rootfs.tar.gz -C /mnt/usb/    
```

### Make pendrive at /dev/sdg an btrfs filesystem
```Bash
sudo wipefs /dev/sdg
sudo mkfs.btrfs -f -d dup -m dup -L extroot /dev/sdg
sudo mkdir -p /mnt/usb/
sudo  mount -t btrfs /dev/sdg /mnt/usb/
sudo btrfs subvolume create /mnt/usb/rootfs
sudo btrfs subvolume create /mnt/usb/rootfs/home
sudo btrfs subvolume create /mnt/usb/rootfs/srv
sudo btrfs subvolume create /mnt/usb/overlay
sudo umount /mnt/usb
sudo  mount -t btrfs -o subvol=/overlay /dev/sdg /mnt/usb/
sudo mkdir -p /mnt/usb/upper/etc/
sudo tee /mnt/usb/upper/etc/rc.local <<EOF
/root/autoprovision-stage2.sh
exit 0
EOF
sudo umount /mnt/usb
sudo cp /var/lib/lxc/openwrt/rootfs/root/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin
sudo chmod 777 ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin
 ``` 
 
### Transfer files to upgrade openwrt for btrfs filesystem
```Bash
cat ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin | pv -b | nc -l -p 3333
ssh root@192.168.1.2
nc 192.168.1.35 3333 > /tmp/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin

# or with scp
scp ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin root@192.168.1.2:/tmp
ssh root@192.168.1.2
ls /tmp
sysupgrade -d 5 -v /tmp/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v2-sysupgrade.bin  
```
## Enter into openwrt and force extroot with btrfs filesystem
```Bash
mkdir -p /mnt/extroot/
mount -t btrfs -o subvol=/rootfs /dev/sda /mnt/extroot
uci set fstab.@global[0].delay_root='15'
uci set fstab.@global[0].anon_swap='0'
uci set fstab.@global[0].anon_mount='0'
uci set fstab.@global[0].auto_swap='0'
uci set fstab.@global[0].auto_mount='0'
uci set fstab.@global[0].check_fs='0'
# Make jffs2 boot acessible
mkdir /overlay-boot
uci get fstab.jffs2 && uci delete fstab.jffs2
uci set fstab.jffs2=mount
uci set fstab.jffs2.target='/overlay-boot'
uci set fstab.jffs2.fstype='jffs2'
uci set fstab.jffs2.device='/dev/mtdblock3'
uci set fstab.jffs2.options='rw,sync'
uci set fstab.jffs2.enabled='1'
# Make usb rootfs
uci get fstab.rootfs && uci delete fstab.rootfs
uci set fstab.rootfs=mount
uci set fstab.rootfs.target='/'
uci set fstab.rootfs.fstype='btrfs'
uci set fstab.rootfs.device="/dev/sda"
uci set fstab.rootfs.options='subvol=/rootfs,noatime,nodiratime,ssd_spread,noacl,space_cache,degraded,discard'
uci set fstab.rootfs.enabled='1'
# Make usb overlay
uci get fstab.overlay && uci delete fstab.overlay
uci set fstab.overlay=mount
uci set fstab.overlay.target='/overlay'
uci set fstab.overlay.fstype='btrfs'
uci set fstab.overlay.device="/dev/sda"
uci set fstab.overlay.options='subvol=/overlay'
uci set fstab.overlay.enabled='0'
# Disable Swap
uci get fstab.diskswap && uci set fstab.diskswap.enabled='0'
uci commit fstab
mkdir -p /tmp/introot
mount --bind / /tmp/introot
tar -C /tmp/introot -cvf - . | tar -C /mnt/extroot -xf -
umount /tmp/introot
mkdir -p /mnt/extroot/etc/
cat >/mnt/extroot/etc/rc.local <<EOF
/root/autoprovision-stage2.sh
exit 0
EOF
umount /mnt/extroot
mount -t btrfs -o subvol=/overlay /dev/sda /mnt/extroot
tar -C /overlay -cvf - . | tar -C /mnt/extroot -xf -
cat >/mnt/extroot/upper/etc/rc.local <<EOF
/root/autoprovision-stage2.sh
exit 0
EOF
umount /mnt/extroot
sync
reboot
```

### FSTAB EXAMPLE

file located at: /etc/config/fstab    

cd ~/openwrt    
python -m SimpleHTTPServer    
cd /etc/config
rm fstab
wget http://192.168.1.35:8000/fstab
mkdir /overlay-boot
mkdir -p /mnt/data
scp ~/openwrt/fstab/fstab root@192.168.1.1:/etc/config/

```Bash
cat /etc/config/fstab

config global
	option anon_swap '0'
	option anon_mount '0'
	option check_fs '1'
	option delay_root '15'
	option auto_swap '0'
	option auto_mount '0'

config swap 'diskswap'
	option device '/dev/sda1'
	option enabled '1'

config mount 'jffs2'
	option target '/overlay-boot'
	option fstype 'jffs2'
	option device '/dev/mtdblock3'
	option options 'rw,sync'
	option enabled '1'

config mount 'f2fs'
	option target '/'
	option fstype 'f2fs'
	option device '/dev/sda2'
	option options 'rw,noatime,sync,background_gc=sync,nouser_xattr,fastboot'
	option enabled '0'

config mount 'btrfs'
	option target '/'
	option fstype 'btrfs'
	option device '/dev/sda4'
	option options 'subvol=/rootfs,noatime,nodiratime,ssd_spread,noacl,space_cache,degraded,discard'
	option enabled '0'

config mount 'ext4'
	option target '/'
	option fstype 'ext4'
	option device '/dev/sda3'
	option options 'rw'
	option enabled '0'

config mount 'overlay'
	option target '/overlay'
	option fstype 'btrfs'
	option device '/dev/sda4'
	option options 'subvol=/overlay'
	option enabled '0'

config mount 'data'
	option target '/mnt/data'
	option fstype 'btrfs'
	option device '/dev/sda4'
	option options 'subvol=/data,noatime,nodiratime,ssd_spread,noacl,space_cache,degraded,discard'
	option enabled '1'
```