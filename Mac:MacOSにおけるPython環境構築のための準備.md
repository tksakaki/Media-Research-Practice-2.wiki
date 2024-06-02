# MacOSにおけるPython環境構築のための準備
## ターミナルの起動方法
* 「アプリケーション」−「ユーティリティ」ー「ターミナル」を選択

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/17f26683-868b-4b1f-8137-999f9611dd8e



## STEP 1: XCodeのインストール
* ターミナルを起動して下記のコマンドを実行する
  * xcode-select --install
* ターミナルでそのままインストールが進んだ場合は、そのままでOKです。下記のダイアログが表示された場合は、「インストール」をクリックしてください.

![image](https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/27002b9b-2bd3-4e45-944f-e281dd1ea951)

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/87623381-2a31-4492-a6f4-11cf7bde663a


## STEP 2: Homebrewのインストール
* ターミナルを起動して下記のコマンドを実行する
  * /bin/bash -c "$(curl -fsSL[ https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh] 
  * 参考：(https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"
* 正常インストールの核に確認方法：下記を実行すると「Homebrew X.X.X」が表示される
  * brew -v


## STEP 3:必要 brewパッケージのインストール
ターミナルを起動して下記のコマンドを実行する
* brew install coreutils
* brew link coreutils