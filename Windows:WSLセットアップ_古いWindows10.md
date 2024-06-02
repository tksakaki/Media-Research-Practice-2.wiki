# Windows10（2021年以前にPCを購入した人/Windowsをアップデートした人） 向けのWSLセットアップ手順です

## 1. PowerShellの起動
* PowerShellを管理者モードで起動してください
  * 検索ボックスに「PowerShell」と入力する
  * 表示された「PowerShell」のうち何もついてないもの（x86やISEなどがついてないもの）を選び、「管理者として起動」もしくは「Run as Adminisrator」を選択する

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/6be73f2e-7e48-4605-bd47-83853c64fe9d


## 2．WSLインストールの準備
* PowerShellで下記のコマンドを入力してください
  * dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

  * dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart


https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/766284d1-429e-435f-84fb-a55d4d3b30d4



## 3．WSLインストールの実行
* PowerShellで下記のコマンドを入力してください
  * Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
  * このコマンドを実行すると、Windowsが再起動します。

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/e404974c-ad5d-4dac-838b-c734fd402816



## 4. Linuxカーネル更新
* ブラウザで下記のURLにアクセスしてwsl_update_x64.msi をダウンロードしてください
  * https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi
* wsl_update_x64.msi を実行してください

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/e85dedee-5eb5-4bd9-82f2-1e59430b1b6a


## 5. Linuxインストール
* Microsoft Storeを開いて，「Ubuntu20.04 LTS」をインストールしてください。
  * https://www.microsoft.com/store/apps/9n6svws3rx71
![image](https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/0c008d2f-2863-4ccd-8f01-4d7d1a283d43)

* インストールが完了したら、「Ubuntu20.04 LTS」を起動してください



## 6. Linuxの設定
再起動後、アプリ「Ubuntu」を起動して下記のように設定してください
* 「Enter new UNIX username:」が表示されたら、そのあとに好きなユーザ名を入力してEnterを押します（何でもよいです。Linux内で利用するユーザ名です）。動画では'tksakaki'を設定しています。
* 「New password:」と表示されたらその後にパスワードを入力してEnterを押します。
  * この際、パスワード入力しようとキーボードを打っても何も表示されませんが、正常な動作です。内部的にはパスワードが入力されています。
* さらに「Retype new password:」と表示されたら同じパスワードを入力してEnterを押します。
  * この際、パスワード入力しようとキーボードを打っても何も表示されませんが、正常な動作です。内部的にはパスワードが入力されています。

https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/1b86064a-dae6-4c0b-8aa5-260ecb0d1d0e

## 7. 完了
* 下図のようなメッセージが表示されたら成功です。おつかれさまでした。
![image](https://github.com/tksakaki/Media-Research-Practice-2/assets/3794141/67c5c9d0-61cd-495b-b00a-389bfd6b4f88)
