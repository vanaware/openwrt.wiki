# Quick OpenWrt Setup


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

### Install some tools after extroot
```Bash
opkg update
opkg install nano 
opkg install luci luci-theme-material
opkg install ppp ppp-mod-pppoe
opkg install odhcp6c odhcpd 
opkg install wpad-mini
opkg install kmod-i2c-core kmod-input-core kmod-input-gpio-keys
opkg install btrfs-progs

```