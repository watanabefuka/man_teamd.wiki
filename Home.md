# NTPの設定方法

## NTPサーバーの設定
1. サーバのタイムゾーンを変更
 ` ` `
sudo timedatectl set-timezone Asia/Tokyo
 ` ` `
2. NTPサーバーとして動作させるために、chronyをインストール
 ` ` `
