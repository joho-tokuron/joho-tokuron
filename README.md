# Windows環境でサーバーを起動する方法
## admin-serverの起動
1. 環境変数を設定する
~~~
PORT=8081
~~~
2. admin-serverを実行する
~~~
./admin-server_win.exe
~~~
3. ブラウザで実行する
http://localhost:8081/ にアクセスする
4. config
configのhostとtokenに以下の値を設定しsaveを押す
host: http://localhost:8080/
token: y11112535fd9fb6764f523b3fa26d402616b34016082202458c5f241bf763b78
## 簡易サーバーの起動
1. 環境変数を設定する
以下のコマンドを実行する
~~~
PORT=8080
~~~
2. サーバーを起動する
procon-serverディレクトリ内で
~~~
./procon-server_win.exe -c setting.json
~~~
というコマンドを実行すると10秒後に試合が開始される