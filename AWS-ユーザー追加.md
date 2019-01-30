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
`aaaaaaaaaaaaaaaaaa`
> ## Sudoers allows particular users to run various commands as  
> ## the root user, without needing the root password.  
> ##  
> ## Examples are provided at the bottom of the file for collections  
> ## of related commands, which can then be delegated out to particular  
> ## users or groups.  
> ##  
> ## This file must be edited with the 'visudo' command.  
>   
> ~~~ 省略 ~~~  
`
/で検索モードにし、wheelを探します

> ## Allows people in group wheel to run all commands  
> # %wheel        ALL=(ALL)       ALL  
>   
> ## Same thing without a password  
> # %wheel  ALL=(ALL)       NOPASSWD: ALL  
>   
> ## Allows members of the users group to mount and unmount the  
> ## cdrom as root  
> # %users  ALL=/sbin/mount /mnt/cdrom, /sbin/umount /mnt/cdrom  
>   
> ## Allows members of the users group to shutdown this system  
> # %users  localhost=/sbin/shutdown -h now  
>   
> /wheel  

# %wheel ALL=(ALL) NOPASSWD: ALLのコメントアウトを外し、escからのwq!で上書き保存します

## 追加ユーザー用キーペアを作成

hogeユーザに切り替えてssh-keygenでキーペアを作ります

[root@xx.xxx.xxx.xxx ec2-user]$ su - hoge
[hoge@xx.xxx.xxx.xxx ~]$ ssh-keygen -t rsa
