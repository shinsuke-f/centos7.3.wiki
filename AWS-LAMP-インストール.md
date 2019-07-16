## Apache PHPインストール
### yumのリセット
`sudo yum -y remove httpd*  `
`sudo yum -y remove php-*  `
`sudo yum clean all  `
  
### yum自体のアップデート
sudo yum -y update  

### epelリポジトリについて
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-releas-6-8.noarch.rpm  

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

## Mysqlインストール
sudo yum list installed | grep mariadb