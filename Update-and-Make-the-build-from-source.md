# Make openwrt build from source

### Step into source folder
```bash
cd ~/openwrt    
mkdir -p logs    
```
### Step into git branch
```bash
git checkout lede-17.01.04-tl-mr3420-v1-usbmount    
```
### Update Files
```bash
git pull  
./scripts/feeds update -a    
./scripts/feeds install -a    
```
### Change config file
```bash
wget https://downloads.lede-project.org/snapshots/targets/ar71xx/tiny/config.seed    
cp config.seed .config    
make defconfig    
make oldconfig    
make menuconfig    
```
### Compile it   
```bash
make download    
FORCE_UNSAFE_CONFIGURE=1 make V=s 2>&1 | tee logs/build.log | grep -i -E "^make.*(error|[12345]...Entering dir)"    
```
### Save config and results for later use
```bash
cp .config bin/targets/ar71xx/generic/tl-mr3420-v1-usbmount.config    
cp .config.init bin/targets/ar71xx/generic/tl-mr3420-v1-usbmount.config.init    
scripts/diffconfig.sh > bin/targets/ar71xx/generic/tl-mr3420-v1-usbmount.diffconfig    
mv bin/targets/ar71xx/generic/*.manifest tl-mr3420-v1-usbmount.manifest    
```
