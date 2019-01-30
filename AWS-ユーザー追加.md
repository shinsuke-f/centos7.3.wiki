参考URL:https://qiita.com/tisk_jdb/items/16ae4a9ba554cd087ca0

## ec2に接続

> [ec2-user@xx.xxx.xxx.xxx ~]$ # ec2-userで接続した状態  
> [ec2-user@xx.xxx.xxx.xxx ~]$ sudo su # root ユーザに切り替え  
> [root@xx.xxx.xxx.xxx ec2-user]$  

## ユーザー追加
> [root@xx.xxx.xxx.xxx ec2-user]$ useradd hoge # ユーザ追加  
> [root@xx.xxx.xxx.xxx ec2-user]$ usermod -G wheel hoge # sudoを使えるグループに所属させる  

## visudoを編集
wheelグループのユーザがsudoコマンドを入力する際のパスワード入力を省略します  
visudoと入力すると編集モードが起動します  

> [root@xx.xxx.xxx.xxx ec2-user]$ visudo  

%wheel  ALL=(ALL)       NOPASSWD: ALL　←コメントアウトを外す  

wqで保存

## 追加ユーザー用キーペアを作成

hogeユーザに切り替えてssh-keygenでキーペアを作ります

[root@xx.xxx.xxx.xxx ec2-user]$ su - hoge
[hoge@xx.xxx.xxx.xxx ~]$ ssh-keygen -t rsa
