# Openwrt at Iomega Storcenter ix2-200
Compile OpenWrt for kirkwood Iomega Storcenter ix2-200    

link: <a href="http://www.cs.cmu.edu/~./ecc/old-dockstar-howto.html">http://www.cs.cmu.edu/~./ecc/old-dockstar-howto.html</a>    
link: [https://archive.openwrt.org/snapshots/trunk/kirkwood/generic/](https://archive.openwrt.org/snapshots/trunk/kirkwood/generic/)

## How Branch was created 
git checkout -b lede-17.01.04-iomega_ix2_200 444add156f2a6d92fc15005c5ade2208a978966c    
git push -u origin lede-17.01.04-iomega_ix2_200

### Step into source folder
```bash
cd ~/openwrt    
mkdir -p logs    
```

### Step into git branch
```bash
git checkout lede-17.01.04-iomega_ix2_200  
```

### Update Files
```bash
git pull  
./scripts/feeds update -a    
./scripts/feeds install -a    
```

### Change config file
```bash 
wget https://downloads.openwrt.org/releases/17.01.4/targets/kirkwood/generic/config.seed 
cp config.seed .config   
#cp lede-17.01.4-kirkwood-iomega_ix2_200.diffconfig .config        
make defconfig    
make oldconfig    
make menuconfig    
```

### Compile it   
```bash
# make dirclean # deletes contents of the directories /bin and /build_dir and additionally /staging_dir and /toolchain and /logs. 
make download  
rm logs/build.log     
FORCE_UNSAFE_CONFIGURE=1 ionice -c 3 nice -n 19 make -j 5 V=s 2>&1 | tee logs/build.log | grep -i -E "^make.*(error|[12345]...Entering dir)"    
ls bin/targets/kirkwood/generic -la
```
### Save config and results for later use f2fs filesystem
```bash
cp .config lede-17.01.4-kirkwood-iomega_ix2_200.config  
scripts/diffconfig.sh > lede-17.01.4-kirkwood-iomega_ix2_200.diffconfig    
mv bin/targets/kirkwood/generic/*.manifest lede-17.01.4-kirkwood-iomega_ix2_200.manifest    
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-sysupgrade.bin lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-sysupgrade.bin  
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-factory.bin lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-factory.bin 
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-sysupgrade.tar lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-sysupgrade.tar
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-initramfs-uImage lede-17.01.4-kirkwood-iomega_ix2_200-initramfs-uImage
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-uImage lede-17.01.4-kirkwood-iomega_ix2_200-uImage 
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-rootfs.ubi lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-rootfs.ubi 
cp ~/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-device-iomega-ix2-200-rootfs.tar.gz lede-17.01.4-kirkwood-iomega-ix2-200-rootfs.tar.gz 
```
### Prepare USB pendrive
```Bash
#sudo mount -t f2fs /dev/sdh2 /mnt/usb
sudo mount -t ext4 /dev/sdh3 /mnt/usb
sudo rm -fr /mnt/usb/*
sudo tar -xvf ~/openwrt/lede-17.01.4-kirkwood-iomega-ix2-200-rootfs.tar.gz -C /mnt/usb/   
sudo cp ~/openwrt/lede-17.01.4-kirkwood-iomega_ix2_200-uImage /mnt/usb/uImage
sudo cp ~/openwrt/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-rootfs.ubi /mnt/usb/rootfs.ubi 
sudo umount /mnt/usb
```

### Prepare to flash openwrt
```Bash
sudo ls /srv/tftp
sudo scp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-factory.bin /srv/tftp/factory.bin
sudo scp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-initramfs-uImage /srv/tftp/initramfs-uImage
sudo scp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-uImage /srv/tftp/uImage
sudo scp /var/lib/lxc/openwrt/rootfs/root/openwrt/bin/targets/kirkwood/generic/lede-17.01.4-kirkwood-iomega_ix2_200-squashfs-rootfs.ubi /srv/tftp/rootfs.ubi

sudo gpasswd --add username dialout
reboot
screen /dev/ttyUSB0 115200
```

### Uboot comand to write to nand flash
```Bash
help
printenv
nand info
setenv mainlineLinux yes
setenv arcNumber 1682 
saveenv
reset

setenv bootargs 'console=ttyS0,115200n8 root=/dev/sda3'
usb start
usb part
ext2ls usb 0:2
ext2load usb 0:2 0x00800000 /uImage
bootm 0x00800000

setenv serverip 192.168.1.35
setenv ipaddr 192.168.1.13
tftpboot 0x01100000 rootfs.ubi
nand write.e 0x01100000 0x400000 0x1C00000
tftpboot 0x2000000 uImage
nand write.e 0x2000000 0x100000 0x300000
setenv bootcmd 'setenv bootargs console=ttyS0,115200n8 ubi.mtd=3 root=ubi0:rootfs rootfstype=ubifs rw; nand read.e 0x800000 0x100000 0x300000; bootm 0x00800000'
saveenv
reset

```