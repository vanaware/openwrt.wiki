Fork lede or openwrt source into local and back to github
--------------------------------------------------------
 
git clone https://github.com/openwrt/openwrt.git openwrt    
cd openwrt    

git remote -v    
origin	https://github.com/lede-project/source.git (fetch)    
origin	https://github.com/lede-project/source.git (push)    

git remote rename origin upstream    
git remote add origin https://github.com/vanaware/openwrt.git    
    
git remote -v     
origin	https://github.com/vanaware/openwrt.git (fetch)    
origin	https://github.com/vanaware/openwrt.git (push)    
upstream	https://github.com/lede-project/source.git (fetch)    
upstream	https://github.com/lede-project/source.git (push)    

git push -u origin master  


***
git fetch upstream    
git checkout master    
git merge upstream/master  
git push -u origin master    

git checkout lede-17.01    
git merge upstream/lede-17.01   
git push -u origin lede-17.01    

***
git checkout lede-17.01  
git checkout -b lede-17.01-tl-mr3420-v1-usbmount lede-17.01  
git push -u origin lede-17.01-tl-mr3420-v1-usbmount   

git checkout -b lede-17.01.04-tl-mr3420-v1-usbmount 444add156f2a6d92fc15005c5ade2208a978966c    
git push -u origin lede-17.01.04-tl-mr3420-v1-usbmount     

***
git config --global user.name "my name"   
git config --global user.email "my@email.address"   



Add modifications and push changes
git add -i    
git commit --signoff    
git push --all    


***
list all branches    
git branch    
  lede-17.01    
* lede-17.01.04-tl-mr3420-v1-uboot    
  lede-17.01.04-tl-mr3420-v1-usbmount    
  master    

Renomear Branch     
git branch -m lede-17.01.04-tl-mr3420-v1-rootfs  lede-17.01.04-u35wf