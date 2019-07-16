# 参考サイト
https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/install-LAMP.html  
https://qiita.com/yamaguchi_takashi/items/d4b7b2693b42679dc3ae  

## Apache PHPインストール  
### yumのリセット  
sudo yum -y remove httpd*  
sudo yum -y remove php-*  
sudo yum clean all  

### yum自体のアップデート  
sudo yum -y update  

### epelリポジトリについて
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm

### remiリポジトリについて
sudo rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm  
sudo sed -i -e "s/enabled = 1/enabled = 0/g" /etc/yum.repos.d/remi.repo

### 各リポジトリのアップデート
sudo yum -y update --enablerepo=epel,remi,remi-php56  

### t1libのインストール
sudo yum -y install --disablerepo=amzn-main --enablerepo=epel libwebp  
sudo yum -y install libmcrypt libtool-ltdl libtidy libXpm libtiff gd-last autoconf automake  
sudo yum -y install --enablerepo=remi,remi-php56 t1lib  

### Apacheのインストール
sudo yum -y install httpd

### php5.6のインストール
sudo yum -y install --disablerepo=amzn-main --enablerepo=remi-php56 php php-opcache php-devel php-mbstring php-mcrypt php-mysql php-phpunit-PHPUnit php-pecl-xdebug php-cli php-common php-pecl-redis php-gd php-fpm php-pear php-xml php-pecl-apcu php-mysqlnd

### php.iniの設定
sudo sed -i -e 's/;default_charset = "iso-8859-1"/default_charset = "UTF-8"/g' /etc/php.ini  
sudo sed -i -e "s/;mbstring.language = Japanese/mbstring.language = Japanese /g" /etc/php.ini  
sudo sed -i -e "s/;mbstring.internal_encoding = EUC-JP/mbstring.internal_encoding = UTF-8/g" /etc/php.ini  
sudo sed -i -e "s/;mbstring.http_input = auto/mbstring.http_input = pass/g" /etc/php.ini  
sudo sed -i -e "s/;mbstring.http_output = SJIS/mbstring.http_output = pass/g" /etc/php.ini  
sudo sed -i -e "s/;mbstring.http_input = auto/mbstring.http_input = pass/g" /etc/php.ini  
sudo sed -i -e "s/;mbstring.encoding_translation = Off/mbstring.encoding_translation = Off/g" /etc/php.ini  
sudo sed -i -e "s/;mbstring.detect_order = auto/mbstring.detect_order = auto/g" /etc/php.ini  
sudo sed -i -e "s/;date.timezone =/date.timezone = Asia\/Tokyo/g" /etc/php.ini  

### httpd起動
sudo systemctl start httpd  
sudo systemctl enable httpd  

## Mysqlインストール
### mariadbがインストールされているか確認  
sudo yum list installed | grep mariadb  

### mysqlがインストールされているか確認
sudo yum list installed | grep mysql

### mysqlがインストールできるか確認
sudo yum info mysql

読み込んだプラグイン:extras_suggestions, langpacks, priorities, update-motd  
↓がでたらパッケージをインストール
> エラー: 表示するパッケージはありません  

### mysql8.0リポジトリの追加（このリポジトリに5.7も含まれています）※パッケージがない場合のみ実行
sudo yum localinstall https://dev.mysql.com/get/mysql80-community-release-el7-1.noarch.rpm -y

### mysql8.0リポジトリの無効化　※パッケージがない場合のみ実行
sudo yum-config-manager --disable mysql80-community

### mysql5.7リポジトリの有効化　※パッケージがない場合のみ実行
sudo yum-config-manager --enable mysql57-community

### mysql5.7がインストールできるか確認
yum info mysql-community-server

### mysqlインストール
sudo yum install mysql-community-server -y
mysqld --version

### 自動起動設定
sudo systemctl start mysqld.service  
sudo systemctl enable mysqld.service  
systemctl status mysqld.service  

