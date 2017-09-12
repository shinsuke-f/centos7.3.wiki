# 参考URL 
http://www.atmarkit.co.jp/flinux/rensai/linuxtips/745textfpdf.html
http://qiita.com/hirohiro77/items/7fe2f68781c41777e507

## xpdfダウンロード

### yum install xpdf

/etc/xpdfrcで以下のコメントアウトを外す
#textEncoding UTF-8

以下のコマンドで変換開始

pdftotext -layout sample.pdf sample.txt