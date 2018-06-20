# kmod compatibility hack

Download file from repositories:    
[https://downloads.openwrt.org/releases/17.01.4/targets/ar71xx/generic/packages/Packages.gz]    
Now lets get magic number from there.    

Unzip file and open it.    
Find for word "Depends: kernel"    

For example: **Depends: kernel (=4.4.92-1-45d282495a15974d60f8edb091d0e2a9)**    

save file .vermagic with number: 
* ar71xx generic targets = 45d282495a15974d60f8edb091d0e2a9
* ramips MT7620 targets =  e19b9950ed08c60448d97dc11fbd6537
* kirkwood generic targets = b8bd86f60f584e07b50723333348e36e

```Bash
cd ~/openwrt   
echo "45d282495a15974d60f8edb091d0e2a9" > .vermagic   
cat .vermagic  
45d282495a15974d60f8edb091d0e2a9  

echo "e19b9950ed08c60448d97dc11fbd6537" > .vermagic 

echo "b8bd86f60f584e07b50723333348e36e" > .vermagic 
```

Now open file ~/openwrt/include/kernel-defaults.mk    
Find for word ".vermagic"  

For example: **grep '=[ym]' $(LINUX_DIR)/.config.set | LC_ALL=C sort | mkhash md5 > $(LINUX_DIR)/.vermagic**  

include line after that to look like

```C++
	grep '=[ym]' $(LINUX_DIR)/.config.set | LC_ALL=C sort | mkhash md5 > $(LINUX_DIR)/.vermagic
# Force $(TOPDIR)/.vermagic	
	cp $(TOPDIR)/.vermagic $(LINUX_DIR)/.vermagic
```

Use at your own risk !    
Do not use changing between versions release, snapshot and trunk repositories    

Also check https://devhub.io/repos/unwireddevices-openwrt