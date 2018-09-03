# Connect to Lenovo EMC px4-300d device BIOS

To connect to serial port of Lenovo EMC px4-300d connect UART TTL cable at:
* Green Wire TX = pin 1 RX
* Black Wire GND = pin 2 GND
* White Wire RX = pin 3 TX
![px4 serial connector](images/px4_serial_connector.png)

You can insert an usb pendrive at usb3 port to boot from.
![px4 usb stick](images/px4_usb_stick.png)



Connect into serial port (baud rate is 115200-N-1) and access BIOS by pressing Del key.    
```
screen /dev/ttyUSB0 115200
```
![px4 bios](images/px4_bios.png)

