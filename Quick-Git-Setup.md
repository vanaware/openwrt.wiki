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


## Get changes from upstream
git fetch upstream    
git checkout master    
git merge upstream/master  
git push -u origin master    

git checkout lede-17.01    
git merge upstream/lede-17.01   
git push -u origin lede-17.01    

git checkout openwrt-18.06
git merge upstream/openwrt-18.06
git push -u origin openwrt-18.06

## Create new branch
### copy from latest version of a branch
git checkout lede-17.01  
git checkout -b lede-17.01-tl-mr3420-v1-usbmount lede-17.01  
git push -u origin lede-17.01-tl-mr3420-v1-usbmount   
### copy from specific version of a branch = version 17.01.4
git checkout -b lede-17.01.04-tl-mr3420-v1-usbmount 444add156f2a6d92fc15005c5ade2208a978966c    
git push -u origin lede-17.01.04-tl-mr3420-v1-usbmount  
### copy from specific version of a branch = version 18.06.0
git checkout -b openwrt-18.06.0-iomega_ix2_200 03b693064b6ad85ce9c57ab0226b986b09c8eb05   
git push -u origin openwrt-18.06.0-iomega_ix2_200

## Set global user
git config --global user.name "my name"   
git config --global user.email "my@email.address"   



##Add modifications and push changes
git add -i    
git commit --signoff    
git push --all   

##Add modifications same commit
git commit --amend    
git push --force    

###Add modifications to the same commit
git add -i     
git commit --amend    
git push --force    


##List all branches    
git branch    
  lede-17.01    
* lede-17.01.04-tl-mr3420-v1-uboot    
  lede-17.01.04-tl-mr3420-v1-usbmount    
  master    

##Renomear Branch     
git branch -m lede-17.01.04-tl-mr3420-v1-rootfs  lede-17.01.04-u35wf


##Update Files from upstream on a forked repository    
###Existing branches    
git fetch upstream
git checkout master
git merge upstream/master
git push --all
git checkout lede-17.01
git merge upstream/lede-17.01
git push --all

###New Branches   
git checkout openwrt-18.06
git merge upstream/openwrt-18.06
git push -u origin openwrt-18.06  
