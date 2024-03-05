# NTPの設定方法

## NTPサーバーの設定　　　　　

1. サーバのタイムゾーンを変更<br>
`sudo timedatectl set-timezone Asia/Tokyo`<br>
2. NTPサーバーとして動作させるために、chronyをインストール<br>
`sudo yum install chrony`<br>
3. /etc/chrony.conf ファイルを編集<br>
`sudo vi  /etc/chrony.conf`
4. ファイル内で allow ディレクティブを設定<br>
**下記の行を追加**<br>
allow <クライアントのネットワーク範囲><br>
例えば、クライアントが 10.0.0.0/16のネットワークにある場合は、以下のようになります。<br>
**allow 10.0.0.0/16 **（TeamD_VPC の範囲）<br>
5. chronyサービスを再起動  
`sudo systemctl restart chronyd`  
6.同期の確認  
`chronyc sources`  
（例）  
```
^? 72-46-61-205.lnk.ne.stat>     0   9     0     -     +0ns[   +0ns] +/-    0ns  
^* 169.254.169.123               3   4   377     1  +5525ns[+9783ns] +/-  738us  
^? coco.presumed.net。
 ```  
上記のように、” ^* “　になっていれば、同期完了。

## クライアント側の設定

1. サーバのタイムゾーンを変更<br>
`sudo timedatectl set-timezone Asia/Tokyo`<br>
2. chronyがインストールされているか確認（AWSはデフォルトで入っている）  
`yum install chrony`  
3. 設定ファイルの編集  
`vi /etc/chrony.d/link-local.sources`  
`server 169.254.169.123 prefer`～の下に追加  
※デフォルトの`server 169.254.169.123 prefer`〜はコメントアウトする  
<span style="color:red;">`server NTPサーバーIPaddress iburst`</span>  
4. 再起動  
`systemctl restart chronyd`  
5. 接続の確認  
`chronyc tracking`

## 時刻がずれた場合の時刻同期の確認
### クライアント側  
1. 時刻を変更（ずらす）  
`date --set="YYYY-MM-DD HH:MM:SS"`  
時刻同期の修正が分かりやすいように時刻のずれは1秒～1分程度にする  
2. 同期確認  
`chronyc tracking`
```
Reference ID    : AC1F01A6 (172.31.1.166)  
Stratum         : 5  
Ref time (UTC)  : Mon Mar 04 08:02:16 2024  
System time     : 28.861740112 seconds slow of NTP time  
Last offset     : -0.000006030 seconds  
RMS offset      : 14.564900398 seconds  
Frequency       : 5.304 ppm slow  
Residual freq   : -0.003 ppm  
Skew            : 0.077 ppm  
Root delay      : 0.000576484 seconds  
Root dispersion : 0.000409129 seconds  
Update interval : 64.6 seconds  
Leap status     : Normal 
```

System time ：NTPサーバーとの時刻のずれ
数回chronyc tracking　を実行し、System time の
値が小さくなっていればOK　
（最終的に　
System time     : 0.000001437 seconds fast of NTP time
程度に値が小さくなる）
