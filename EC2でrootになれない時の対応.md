１．問題のあるサーバーの停止させる<br>
２．新規インスタンス(作業用)を立ち上げ、起動　※インスタンスはなんでもよい(VPC同じがいい)<br>
３．EBS(RLASTIC BLOCK STORE)のボリューム一覧ページに移動し問題のあるサーバーのボリュームをデタッチにする<br>
４．デタッチしたボリュームを新規インスタンスのボリュームとしてアタッチするこのときのボリュームパスを覚えて置く<br>
５．新規インスタンスにSSHでログインしrootになる<br>
６．コマンドで「lsblk」を実行し一番したの対象ボリュームが2つ表示されているか確認する<br>
以下のリストのなかにような感じになっているか-x*** の***とボリュームパスの/dev/***と同じものがあればOK<br>
> NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT<br>
> xvda    202:0    0    8G  0 disk<br>
> -xvda1  202:1    0    8G  0 part /<br>
> xvdf    202:80   0   10G  0 disk<br>
> -xvdf1  202:1    0    8G  0 part /<br><br>
７．マウント用のフォルダを作成する<br>
    mkdir /emergency_mount<br>
８．マウントを行う<br>
	mount /dev/x***1 /emergency_mountと<br>
９．マウントがされているか「lsblk」で確認する<br>
	以下のような形になっていればOK<br>
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT<br>
xvda    202:0    0    8G  0 disk<br>
-xvda1  202:1    0    8G  0 part /<br>
xvdf    202:80   0   10G  0 disk<br>
-xvdf1  202:1    0    8G  0 part /emergency_mount<br>
１０．cd /emergency_mount/etc/sudoers.d/の中身を編集する<br>
　　その時:wqで保存する際、末尾に「!」をつけること<br>
１１．マウントの解除を行う<br>
　　umount -l /emergency_mount<br>
１２．作業用に立ち上げたインスタンスを停止する<br>
１３．作業用にアタッチしていたボリュームをデタッチし、元のサーバーにアタッチする<br>
１４．問題のあったサーバーを立ち上げSSHでログインする<br>
１５．sudo su でログインできるか確認する<br>