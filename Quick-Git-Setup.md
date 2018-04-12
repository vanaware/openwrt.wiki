Fork lede or openwrt source into local and back to github
--------------------------------------------------------

git clone https://github.com/lede-project/source.git openwrt    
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

git checkout lede-17.01
git merge upstream/lede-17.01


  