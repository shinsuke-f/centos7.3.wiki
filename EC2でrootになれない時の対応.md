１．問題のあるサーバーの停止させる
２．新規インスタンス(作業用)を立ち上げ、起動　※インスタンスはなんでもよい(VPC同じがいい)
３．EBS(RLASTIC BLOCK STORE)のボリューム一覧ページに移動し問題のあるサーバーのボリュームをデタッチにする
４．デタッチしたボリュームを新規インスタンスのボリュームとしてアタッチするこのときのボリュームパスを覚えて置く
５．新規インスタンスにSSHでログインしrootになる
６．コマンドで「lsblk」を実行し一番したの対象ボリュームが2つ表示されているか確認する
以下のリストのなかにような感じになっているか-x*** の***とボリュームパスの/dev/***と同じものがあればOK
    NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
	xvda    202:0    0    8G  0 disk
	-xvda1  202:1    0    8G  0 part /
	xvdf    202:80   0   10G  0 disk
	-xvdf1  202:1    0    8G  0 part /
７．マウント用のフォルダを作成する
    mkdir /emergency_mount
８．マウントを行う
	mount /dev/x***1 /emergency_mountと
９．マウントがされているか「lsblk」で確認する
	以下のような形になっていればOK
    NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
	xvda    202:0    0    8G  0 disk
	-xvda1  202:1    0    8G  0 part /
	xvdf    202:80   0   10G  0 disk
	-xvdf1  202:1    0    8G  0 part /emergency_mount
１０．cd /emergency_mount/etc/sudoers.d/の中身を編集する
　　その時:wqで保存する際、末尾に「!」をつけること
１１．マウントの解除を行う
　　umount -l /emergency_mount
１２．作業用に立ち上げたインスタンスを停止する
１３．作業用にアタッチしていたボリュームをデタッチし、元のサーバーにアタッチする
１４．問題のあったサーバーを立ち上げSSHでログインする
１５．sudo su でログインできるか確認する