# Macでuv/Pythonをインストールする手順を説明する
## STEP 1: uvのインストール
* ターミナルを起動して下記のコマンドを実行する
```
sudo apt install pip
```
* WSLで下記のコマンドを実行する
```
curl -LsSf https://astral.sh/uv/install.sh | sh
echo '. "$HOME/.local/bin/env"' >> ~/.zshrc
echo 'eval "$(uv generate-shell-completion zsh)"' >> ~/.zshrc
echo 'eval "$(/usr/libexec/path_helper)"' >> ~/.zshrc
```


## STEP 2: Pythonのインストール
* WSLを起動して下記のコマンドを実行する
```
uv python install 3.12
uv python pin 3.12
```

* 下記のコマンドを実行する
```
uv python pin
```
* 下記のように表示されたらインストール成功
```
3.12
```

## STEP 3: jupyterlabのインストール
* WSLを起動して下記のコマンドを実行する

```
mkdir ~/Documents/sds_programming_a
cd ~/Documents/sds_programming_a
```

* WSLで下記のコマンドを実行する
```
uv init
uv venv
source .venv/bin/activate
pip install jupyterlab
```

* WSLで下記のコマンドを実行して、表示された内容のうち「http://127.0.0.1~~」をコピーする
```
jupyter-lab --no-browser

    To access the server, open this file in a browser:

        file:///home/sakaki/.local/share/jupyter/runtime/jpserver-272-open.html

    Or copy and paste one of these URLs:

        http://localhost:8888/lab?token=3913e4a47630b8d5075db58ba7f5651ec05b9bf4a3d4ebd4

     or http://127.0.0.1:8888/lab?token=3913e4a47630b8d5075db58ba7f5651ec05b9bf4a3d4ebd4
```
* ブラウザを起動して、コピーした下記のリンクにアクセスし、jupyter-labが起動していることを確認する
```
http://127.0.0.1:8888/lab?token=3913e4a47630b8d5075db58ba7f5651ec05b9bf4a3d4ebd4
```

## STEP 4: 講義環境の準備
* WSLで下記のコマンドを実行する
```
sudo apt install cmake
pip install face_recognition
```