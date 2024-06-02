# Windows11 / Windows10（2020年以降にPCを購入した人/Windowsをアップデートした人）

## 1. PowerShellの起動
* PowerShellを管理者モードで起動してください
  * 検索ボックスに「PowerShell」と入力する
  * 表示された「PowerShell」のうち何もついてないもの（x86やISEなどがついてないもの）を選び、「管理者として起動」もしくは「Run as Adminisrator」を選択する

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/6be73f2e-7e48-4605-bd47-83853c64fe9d


## 2. WSLのインストール
* PowerShellで下記のコマンドを入力してEnterを押してしてください。

```
wsl --install
```

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/b47e0fe0-f096-4dc9-87cc-176d33ef744b




##  3．PCの再起動
* 下記のようなメッセージが表示されたらインストール成功です。
![image](https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/1e1b5846-16c8-4a80-8eaf-ea595e0a47d2)
* PCを再起動してください。


## 4. Linuxの設定
* 再起動後、アプリ「Ubuntu」を起動して下記のように設定してください
* 「Enter new UNIX username:」が表示されたら、そのあとに好きなユーザ名を入力してEnterを押します（何でもよいです。Linux内で利用するユーザ名です）。動画では'tksakaki'を設定しています。
* 「New password:」と表示されたらその後にパスワードを入力してEnterを押します。
  * この際、パスワード入力しようとキーボードを打っても何も表示されませんが、正常な動作です。内部的にはパスワードが入力されています。
* さらに「Retype new password:」と表示されたら同じパスワードを入力してEnterを押します。
  * この際、パスワード入力しようとキーボードを打っても何も表示されませんが、正常な動作です。内部的にはパスワードが入力されています。

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/b46e9870-2601-4d98-83ec-c24a71607661

## 5. 完了
* 下図のようなメッセージが表示されたら成功です。おつかれさまでした。
https://lh6.googleusercontent.com/hz3sp43CDs81CCrVeXF5tGdRGikQDNoNq625VsgjPioa2uItrYMJYK2xZbSyGj94M-NYFx-eBuIg3te8E8_s0WuqhK3EKLu1mjgf--uzH6ZGlZUrWd1AN5ZQkGdxD-JTQA=w1280