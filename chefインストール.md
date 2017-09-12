# 参考サイト
http://gomocool.net/gomokulog/?p=671  
http://qiita.com/smallpalace/items/47c99f6f125e91029b2f  
http://qiita.com/nagane/items/af987cff97cbaf649db7  
http://shusatoo.net/infra/chef/vagrant-chef-solo-php-mysql-development-environment/  

## 1.chefdkのインストール 
wget https://opscode-omnibus-packages.s3.amazonaws.com/el/6/x86_64/chefdk-0.7.0-1.el6.x86_64.rpm  

## 2.
rpm -ivh chefdk-0.7.0-1.el6.x86_64.rpm  

## 3.
yum install rsync openssh-clients  

## 4.
yum install wget vim man  

## 5.
chef gem install knife-solo  

## 6.
recipes 編集  
#レポジトリ初期化  
knife solo init ./chef-repo  

cd chef/  
knife cookbook create apache -o ./site-cookbooks  
knife cookbook create php -o ./site-cookbooks  
knife cookbook create mysql -o ./site-cookbooks  
knife cookbook create remi -o ./site-cookbooks  
knife cookbook create localedef -o ./site-cookbooks  
  
chef-client -z -j menu.json  