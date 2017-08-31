# CENTOS7.3 環境構築

## 参考サイト
### PHP インストール
http://qiita.com/ozawan/items/caf6e7ddec7c6b31f01e
### MYSQL インストール
http://qiita.com/knife0125/items/a2c0ede8097f9a7695cd  
https://weblabo.oscasierra.net/installing-mysql56-centos7-yum/  
### OPENSSLインストール
http://qiita.com/shadowhat/items/68fd55b532c04b13acf5
### メールサーバー構築手順（Postfix / Dovecot） 
https://genchan.net/it/server/1566/  
http://qiita.com/tachitechi/items/895bf9c63356ee0751b5  
https://centossrv.com/postfix.shtml  
https://yoshinorin.net/2016/08/07/local-mailserver/ (vagrant用)  
http://qiita.com/shomatan/items/d48333db0d8385ec4460 (vagrant用)  

### ファイヤーウォール設定
http://qiita.com/sky_y/items/b92fa6ba57d926f25370

## yumアップデート
yum update

## EPELリポジトリ
yum install epel-release

## Remiリポジトリ
rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm

## mysql インストール
### mariaDB削除  
yum remove mariadb-libs  
rm -rf /var/lib/mysql/  

### MYSQLをyumリポジトリに追加
yum localinstall http://dev.mysql.com/get/mysql57-community-release-el6-7.noarch.rpm

### リポジトリに追加したことを確認
yum repolist all 

### MYSQL 5.7とMYSQL5.6の有効/無効は反転させる
yum -y install yum-utils  
yum-config-manager --disable mysql57-community  
yum-config-manager --enable mysql56-community  

### 利用できる MySQL Community Server の確認
yum info mysql-community-server

### MySQL Community Server のインストール
yum -y install mysql-community-server

### インストール完了!! バージョンを確認
mysqld --version

## PHP5.6をインストール
yum install -y --enablerepo=remi,remi-php56 php php-devel php-pear php-mbstring php-xml php-mcrypt php-gd php-pecl-xdebug php-opcache php-pecl-apcu php-fpm php-phpunit-PHPUnit php-mysqlnd

### インストール確認
rpm -qa | grep php  
php --version  

# php.iniを編集
cp /etc/php.ini /etc/php.ini.bk

vi /etc/php.ini

`date.timezone = "Asia/Tokyo"`  
`mbstring.language = Japanese`  
`mbstring.internal_encoding = UTF-8`  
`mbstring.http_input = UTF-8`  
`mbstring.http_output = pass`  
`mbstring.encoding_translation = On`  
`mbstring.detect_order = auto`  
`mbstring.substitute_character = none` 

## mod_ssl をインストール
yum -y install mod_ssl

## opensslインストール
### インストール
cd /usr/local/src  
wget https://www.openssl.org/source/openssl-1.0.2l.tar.gz  
tar xvzf openssl-1.0.2l.tar.gz  
cd openssl-1.0.2l  
./config -fPIC shared  
make  
make install  

### ライブラリ参照追加設定
vi /etc/ld.so.conf

以下に追加  
`/usr/local/ssl/lib  #←これを追加`  
`include ld.so.conf.d/*.conf`  

### 反映コマンド
ldconfig

### 反映確認
ldconfig -p | grep ssl

`libssl3.so (libc6,x86-64) => /lib64/libssl3.so`  
`libssl.so.10 (libc6,x86-64) => /lib64/libssl.so.10`  
`libssl.so.6 (libc6,x86-64) => /lib64/libssl.so.6`  
`libssl.so.1.0.0 (libc6,x86-64) => /usr/local/ssl/lib/libssl.so.1.0.0  #<-これがあればOK`  
`libssl.so (libc6,x86-64) => /usr/local/ssl/lib/libssl.so`  
`libssl.so (libc6,x86-64) => /lib64/libssl.so`  
`libevent_openssl-2.0.so.5 (libc6,x86-64) => /lib64/libevent_openssl-2.0.so.5`  
`libcrypto.so.1.0.0 (libc6,x86-64) => /usr/local/ssl/lib/libcrypto.so.1.0.0`  
`libcrypto.so (libc6,x86-64) => /usr/local/ssl/lib/libcrypto.so`  

### バージョン確認
/usr/local/ssl/bin/openssl version  
`OpenSSL 1.0.2l  25 May 2017`

# Composerをインストール
## ダウンロード
curl -sS https://getcomposer.org/installer | php

## パスが通っている場所にリネームする
mv composer.phar /var/www/eccube

## host設定
vi /etc/httpd/conf.d/vhost.conf  
`# Listen for virtual host requests on all IP addresses`  
`NameVirtualHost *:80`  
`<VirtualHost *:80>`  
`DocumentRoot /var/www/eccube/html`  
`ServerName eccube.local`  
`# Other directives here`  
`</VirtualHost>`

## apache起動
systemctl start httpd  
systemctl enable httpd

## mysql起動 / 自動起動設定
systemctl start mysqld  
systemctl enable mysqld

## mysql DB追加
### rootパスワード設定
mysql -u root -p  
password なし  
`UPDATE mysql.user SET Password=PASSWORD('パスワード') WHERE User='root';  `  
`FLUSH PRIVILEGES;  `  
`exit  `  
systemctl restart mysqld    

### ユーザーおよびユーザー権限追加
`create user 'ユーザー名'@'%' identified by 'パスワード';  `  
`grant all on *.* to 'ユーザー名'@'%' identified by 'パスワード';`  
`create user 'ユーザー名'@'localhost' identified by 'パスワード';  `  
`grant all on *.* to 'ユーザー名'@'localhost' identified by 'パスワード';`  
※ユーザー名は同じ

### DB作成
`CREATE DATABASE eccube CHARACTER SET utf8;`

## 自己証明書作成
### 作成
cd /etc/httpd/conf  
mkdir ssl  
cd ssl  
openssl genrsa -out eccube.key 2048   
openssl req -new -key eccube.key -out eccube.csr  
openssl x509 -in eccube.csr -out eccube.crt -req -signkey eccube.key -days 3650  

### vhost.confに反映
vi /etc/httpd/conf.d/vhost.conf   
`<VirtualHost *:443>`  
    `SSLEngine on`  
    `SSLCertificateFile /etc/httpd/conf/ssl/eccube.crt`  
    `SSLCertificateKeyFile /etc/httpd/conf/ssl/eccube.key`  
    `DocumentRoot /var/www/eccube/html`  
    `ServerName eccube.local`  
`</VirtualHost>`  

### apache再起動
systemctl restart httpd  

## 静的ファイルのキャッシュを保持しないようにする(vagrant)
### vhostに書き込む
vi /etc/httpd/conf.d/vhost.conf  
`<Directory /var/www/eccube/html/>`  
    `EnableMMAP Off`  
    `EnableSendfile Off`  
`</Directory>`  

### apache再起動
systemctl restart httpd 

## メールサーバー構築手順

### Postfixインストール(送信用)
yum -y install postfix  

### Postfix設定
vi /etc/postfix/main.cf

`myhostname = mail.eccube.local #追加（FQDN名を設定）`  
`mydomain = eccube.local  #追加（自ドメイン名を設定）`  
`myorigin = $mydomain  #追加（ローカルのメール送信元メールアドレス@以降にドメイン名付与）`  
`inet_interfaces = all  #　変更（外部からのメール受信を許可）`  
`inet_protocols = ipv4`  
`mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain #変更（自ドメイン宛メールを受信できるようにする）`  
`mynetworks_style = subnet`  
`mynetworks = 192.168.100.0/24, 127.0.0.0/8`  
`relay_domains = $mydestination `  
`home_mailbox = Maildir/  #追加（メールボックス形式をMaildir形式にする）`  
`smtpd_banner = $myhostname ESMTP unknown #追加（メールサーバソフト名の隠蔽）`   

以下を最終行へ追加  
`#追加設定（SMTP-Auth設定）`  
`smtpd_sasl_auth_enable = yes`  
`smtpd_tls_auth_only = no`  
`broken_sasl_auth_clients = yes`  
`smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination`  

`#追加設定（受信メールサイズ制限）`  
`message_size_limit = 10485760`  

`local_recipient_maps =`  
`luser_relay = unknown_user@localhost `  

### master.cf編集
vi /etc/postfix/master.cf

`submission inet n       -       n       -       -       smtpd #コメントアウト外す`  
  `-o smtpd_sasl_auth_enable=yes #コメントアウト外す`  
  `-o smtpd_client_restrictions=permit_sasl_authenticated,reject #追加`  
  `-o milter_macro_daemon_name=ORIGINATING`  

### SMTP認証設定 
yum -y install cyrus-sasl　#cyrus-saslインストール  
systemctl start saslauthd #saslauthdを起動  
systemctl enable saslauthd #saslauthdを自動起動する設定  

### SMTP認証用ユーザー名、パスワードとシステムのユーザー名、パスワードを別々にする場合
vi /etc/sasl2/smtpd.conf  
`pwcheck_method: saslauthd  `  
`↓  `  
`pwcheck_method: auxprop　←　変更  `  

mkdir -p /etc/skel/Maildir/{new,cur,tmp}　←　新規ユーザー追加時に自動でMaildir形式メールボックス作成  
chmod -R 700 /etc/skel/Maildir/　←　メールボックスパーミッション設定  

### 存在しないユーザー宛メールの破棄
  
vi /etc/postfix/main.cf　←　Postfix設定ファイル編集  
以下を最終行へ追加(存在しないユーザー宛メールをunknown_userへ配送)  
`local_recipient_maps =`  
`luser_relay = unknown_user@localhost`  

echo unknown_user: /dev/null >> /etc/aliases　←　unknown_user宛メールを破棄  
newaliases　←　/etc/aliases変更反映  

### Postfix起動
systemctl restart postfix  
systemctl enable postfix  

### ポート開放
TCP25 TCP587のポートを開放する  

## Dovecotインストール
yum -y install dovecot  

### Dovecot設定
vi /etc/dovecot/conf.d/10-mail.conf  
`mail_location = maildir:~/Maildir　←　追加(メールボックス形式をMaildir形式とする)`  
`valid_chroot_dirs = /home　←　追加※OpenSSH+Chrootを導入している場合のみ`  

vi /etc/dovecot/conf.d/10-auth.conf  
`disable_plaintext_auth = no　←　追加(プレインテキスト認証を許可)`  

vi /etc/dovecot/conf.d/10-ssl.conf
`ssl = no　←　SSL接続無効`  

### Dovecot起動
systemctl start dovecot  
systemctl enable dovecot  

### ポート開放
TCP110番ポート開放  

## メールユーザー追加
useradd -s /sbin/nologin centos　←　ユーザー追加  
passwd centos　←　パスワード設定  
echo "パスワード" | saslpasswd2 -p -u linux.centossrv.com -c centos　←　SMTP認証用ユーザー／パスワード登録  
sasldblistusers2　

chgrp postfix /etc/sasldb2　←　sasldb2所有グループをpostfixに変更※最初の1回のみ

saslpasswd2 -d centos -u linux.centossrv.com　←　SMTP認証用ユーザー名、パスワード削除









