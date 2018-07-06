kirkwood: add support for Iomega Storcenter ix2-200

Iomega Storcenter ix2-200 is a dual SATA NAS powered by a Marvell
 Kirkwood SoC clocked at 1GHz. It has 256MB of RAM and 32MB of 
 flash memory, 3x USB 2.0 and 1x 1Gbit/s NIC

Specification:
- SoC: Marvell Kirkwood 88F6281
- CPU/Speed: 1000Mhz
- Flash-Chip: Hynix NAND 
- Flash size: 32 MiB, SLC, erase size: 16 KiB, page size: 512, OOB size: 16
- RAM: 256MB
- LAN: 1x 1000 Mbps Ethernet
- WiFi: none
- 3x USB 2.0
- UART: for serial console

Installation:
1. download factory.bin and sysupgrade.bin
2. format usb pendrive with 1 ext2 partition
    ```
    mkfs.ext2 -L ext2 /dev/sdh1
    ```
3. extract openwrt from sysupgrade.bin into pendrive
    ```
    mount -t ext2 /dev/sdh1 /mnt
    rm -fr /mnt/*
    tar -vxf sysupgrade.bin sysupgrade-iomega_ix2_200/root -O | cat >> root.squashfs
    unsquashfs -f -d /mnt/ root.squashfs
    rm -f root.squashfs
    tar -vxf sysupgrade.bin sysupgrade-iomega_ix2_200/kernel -O | cat >> /mnt/uImage
    cp factory.bin /mnt/factory.bin
    umount /mnt
    ```
4. access uboot environment with serial cable and run
    ```
    setenv bootcmd 'setenv bootargs console=ttyS0,115200n8 root=/dev/sda1; usb start; ext2load usb 0:1 0x00800000 /uImage; bootm 0x00800000'
    run bootcmd
    ```
5. log into openwrt and install uImage and factory.bin into flash
    ```
    cat /proc/mtd
    ubiformat /dev/mtd3
    ubiformat /dev/mtd3 -f /factory.bin
    mtd erase kernel
    mtd write /uImage kernel
    ```
6. access uboot environment again
    ```
    setenv mainlineLinux yes
    setenv arcNumber 1682 
    saveenv
    reset
    setenv console 'console=ttyS0,115200n8'
    setenv mtdparts 'mtdparts=orion_nand:0x100000@0x000000(u-boot)ro,0x20000@0xA0000(u-boot environment)ro,0x300000@0x100000(kernel),0x1C00000@0x400000(ubi)'
    setenv bootargs_root 'root='
    setenv bootcmd 'setenv bootargs ${console} ${mtdparts} ${bootargs_root}; nand read.e 0x800000 0x100000 0x300000; bootm 0x00800000'
    saveenv
    reset
    ```
7. access openwrt by dhcp ip address assigned by your router (pex: 192.168.1.113)

