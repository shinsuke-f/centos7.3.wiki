## 参考サイト  
https://jp.globalsign.com/support/faq/93.html　←キーの生成
https://www.geotrust.co.jp/support/ssl/csr/apache_openssl_new.html　←CSR生成

## CSR生成
SSLの申請にはCSRが必要な為、サーバー内で生成する

### キー作成  
> openssl genrsa -des3 -out ./ssl.key/xxxxxxx.key 2048  
> openssl genrsa -out ./ssl.key/xxxxxxx.key 2048  ←キーなし生成  

### CSR作成  
> openssl req -new -key （秘密鍵ファイル名） -out （CSRファイル名）  
> 例： openssl req -new -key newkey.pem -out newcsr.pem   

情報を入力する
> Country Name (2 letter code) [AU]:JP (国名)  
> State or Province Name (full name) [Some-State]:Kanagawa  
> Locality Name (eg, city) []:Kawasaki  
> Organization Name (eg, company) [Internet Widgits Pty Ltd]:DigiCert Japan Security G.K.(組織名)
> Organizational Unit Name (eg, section) []:System1  (部門名)  
> Common Name (eg, YOUR name) []:sample.geotrust-japan.jp (コモンネーム)  
> Email Address []: ←空でOK  
> A challenge password []:　←空でOK  
> An optional company name []:　←空でOK  

CSR完成　SSLストアに登録する


