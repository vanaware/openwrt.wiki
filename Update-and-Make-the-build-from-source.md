cd ~/openwrt    
mkdir -p logs    

git checkout lede-17.01.04-tl-mr3420-v1-usbmount    
git pull    

***
./scripts/feeds update -a    
./scripts/feeds install -a    
wget https://downloads.lede-project.org/snapshots/targets/ar71xx/tiny/config.seed    
cp config.seed .config    
make defconfig    
make oldconfig    
make menuconfig    
   
make download    
FORCE_UNSAFE_CONFIGURE=1 make V=s 2>&1 | tee logs/build.log | grep -i -E "^make.*(error|[12345]...Entering dir)"    

cp .config bin/targets/ar71xx/generic/tl-mr3420-v1-usbmount.config    
cp .config.init bin/targets/ar71xx/generic/tl-mr3420-v1-usbmount.config.init    
scripts/diffconfig.sh > bin/targets/ar71xx/generic/tl-mr3420-v1-usbmount.diffconfig    
mv bin/targets/ar71xx/generic/*.manifest tl-mr3420-v1-usbmount.manifest    

