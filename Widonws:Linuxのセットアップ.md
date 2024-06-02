# WSLのLinuxに「Pythonのインストールに必要なツール」をインストールする手順です。


## 1. PowerShellとWSLの起動
PowerShellを通常モードで起動してください
* 検索ボックスに「PowerShell」と入力する
* 表示された「PowerShell」のうち何もついてないもの（x86やISEなどがついてないもの）をクリックする（管理者モードを選ぶ必要は有りません）
* PowerShellに「wsl」を入力してWSLを起動してください
* WSLが起動すると、PowerShellの表示が下記のようになります
   ```
   [tksakaki]@[TestWindows-o]:/mnt/Users/tksakaki
   ```
  * ※[tksakaki]には自分がLinuxに設定したユーザ名が入ります。[TestWindows-o]には自分のPC名が入ります

* 表示が「root@PC名」になる場合の対処方法 => [WSLがrootで起動してしまう現象](https://zenn.dev/ohno/articles/48ed2935c5094f)


## 2. Linuxのセットアップ その１
* WSLが起動していない場合は、PowerShellでWSLを起動してください。
* WSLが起動したら、下記のコマンドを入力してください
  * sudo apt update
* 下記のメッセージが表示されるので、Linuxに設定したパスワードを入力してください
  ```
  [sudo] password for tksakaki※ : 
  ```
  * ※tksakakiには自分がLinuxに設定したユーザ名が入ります。
* 下記のメッセージが表示されたら「Y」入力してエンターを押して下さい。
  ```
  「Do you want to continue?  [Y/n]
  ```
* 1分ほど待ってwslの入力画面に戻ったら完了です
  ```
  tksakaki@TestWindows-o:/mnt/Users/tksakaki
  ```
  * ※tksakakiには自分がLinuxに設定したユーザ名が入ります。TestWindows-oには自分のPC名が入ります


## 3. Linuxのセットアップ その２
* WSLが起動していない場合は、PowerShellでWSLを起動してください。
* WSLに下記のコマンドを入力してください
  * sudo apt install build-essential git
* 下記のメッセージが表示されるので、Linuxに設定したパスワードを入力してください
  ```
  [sudo] password for tksakaki※ : 
  ```
  * ※tksakakiには自分がLinuxに設定したユーザ名が入ります。

* 下記のメッセージが表示されたら「Y」入力してエンターを押して下さい。
  ```
  「Do you want to continue?  [Y/n]
  ```
  * ※この後は何も入力はないので動画は飛ばして大丈夫です。

* 5分ほど待ってwslの入力画面に戻ったら完了です
  ```
  tksakaki@TestWindows-o:/mnt/Users/tksakaki
  ```
  * ※tksakakiには自分がLinuxに設定したユーザ名が入ります。TestWindows-oには自分のPC名が入ります


## 4. Linuxのセットアップ その3
* WSLが起動していない場合は、PowerShellでWSLを起動してください。
* WSLに下記のコマンドを入力してください
  * sudo apt install libffi-dev libssl-dev zlib1g-dev liblzma-dev libbz2-dev libreadline-dev libsqlite3-dev libopencv-dev tk-dev python-is-python3
* 下記のメッセージが表示されるので、Linuxに設定したパスワードを入力してください
  ```
  [sudo] password for tksakaki※ : 
  ```
  * ※tksakakiには自分がLinuxに設定したユーザ名が入ります。
* 下記のメッセージが表示されたら「Y」入力してエンターを押して下さい。
  ```
  「Do you want to continue?  [Y/n]
  ```
  * ※この後は何も入力はないので動画は飛ばして大丈夫です。

* 10分ほど待ってwslの入力画面に戻ったら完了です
  ```
  tksakaki@TestWindows-o:/mnt/Users/tksakaki
  ```
  * ※tksakakiには自分がLinuxに設定したユーザ名が入ります。TestWindows-oには自分のPC名が入ります