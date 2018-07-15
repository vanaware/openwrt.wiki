#The goal is create a firmware to install LEDE to Xunlong Orange Pi Lite device.

To connect to serial port of Kimax U35WF connect UART TTL cable at:
* Green Wire = TX  (pin 1)
* White Wire = RX  (pin 2)
* Black Wire = GND (pin 3)

You may use a cable with PL2303 like this one= http://s.aliexpress.com/2Q3eu2Q7    
And follow this picture also =  http://postimg.org/image/l6xt09hrj    

```
sudo gpasswd --add username dialout
reboot
screen /dev/ttyUSB0 115200
To end the session, use Ctrl-A,Shift-K.  
```


![uart connection](images/D799px-Orange_Pi_One_UART.jpg)

```bash
ls bin/targets/sunxi/cortexa7/ -la

zcat openwrt-sunxi-cortexa7-sun8i-h3-orangepi-lite-squashfs-sdcard.img.gz | sudo dd of=/dev/sdh
or
zcat openwrt-sunxi-cortexa7-sun8i-h3-orangepi-lite-ext4-sdcard.img.gz | sudo dd of=/dev/sdh
```


