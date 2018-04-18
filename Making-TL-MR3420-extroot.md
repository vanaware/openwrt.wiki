# Making TL-MR3420 extroot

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

#sudo cp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/ar71xx/generic/lede-ar71xx-generic-tl-mr3420-v1-squashfs-sysupgrade.bin ~/openwrt/lede-ar71xx-generic-tl-mr3420-v1-squashfs-sysupgrade.bin
#sudo chmod 777 ~/openwrt/lede-ar71xx-generic-tl-mr3420-v1-squashfs-sysupgrade.bin

sudo cp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/ar71xx/generic/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-squashfs-sysupgrade.bin ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-squashfs-sysupgrade.bin
sudo chmod 777 ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-squashfs-sysupgrade.bin
```

### Transfer files to upgrade openwrt
```Bash
cat ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin | pv -b | nc -l -p 3333
ssh root@192.168.1.2
nc 192.168.1.35 3333 > /tmp/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin

# or with scp
scp ~/openwrt/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin root@192.168.1.2:/tmp
ssh root@192.168.1.2
ls /tmp
sysupgrade -d 5 -v /tmp/lede-17.01.4-ar71xx-generic-tl-mr3420-v1-usbmount-v1-sysupgrade.bin  
```
### Enter into openwrt
```Bash
telnet 192.168.1.1
passwd root
reboot
ssh root@192.168.1.1
```

### Turn USB Power on
```Bash
cat /sys/kernel/debug/gpio
GPIOs 0-19, platform/ath79-gpio, ath79:
 gpio-0   (                    |tp-link:green:qss   ) out hi    
 gpio-1   (                    |tp-link:green:system) out lo    
 gpio-6   (                    |USB power           ) out hi    
 gpio-8   (                    |tp-link:green:3g    ) out hi    
 gpio-11  (                    |reset               ) in  hi    
 gpio-12  (                    |qss                 ) in  hi    

GPIOs 502-511, pci/0000:00:00.0, ath9k-phy0:
 gpio-502 (                    |ath9k-phy0          ) out lo 
 
echo 1 > /sys/class/gpio/gpio6/value 
```

### Enter into openwrt and force extroot
```Bash
mkdir -p /mnt/extroot/
mount -t f2fs /dev/sda2 /mnt/extroot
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
sync
reboot
```

### Install some tools after extroot
```Bash
opkg update
opkg install nano

```