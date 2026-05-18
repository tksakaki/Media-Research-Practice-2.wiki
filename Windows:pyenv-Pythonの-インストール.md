# Windowsでpyenv/Pythonをインストールする手順を説明する
## STEP 1: pyenvのインストール
* PowerShellからWSLを起動して下記のコマンドを実行する
```
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
```
* WSLで下記のコマンドを実行して，出力を確認する
```
echo $SHELL
```
* 出力に従って下記のように下記のコマンドを出力する
  * zsh（/usr/local/bin/zshや/bin/zsh等）の場合
   ```
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
   echo 'eval "$(pyenv init -)"' >> ~/.zshrc

   source ~/.zshrc
   ```
  * bash（/usr/local/bin/bashや/bin/bash）の場合
   ```
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
   echo 'eval "$(pyenv init -)"' >> ~/.bash_profile

   source ~/.bash_profile
   ```

## STEP 2: Pythonのインストール
* WSLを起動して下記のコマンドを実行する
```
pyenv install 3.12.10
```
* WSLで下記のコマンドを実行する
```
pyenv versions
```
* 下記のように表示されたらインストール成功
```
* system
  3.12.10 (set by /Users/tksakaki/.python-version)
```

## STEP 3: jupyterlabのインストール
* WSLを起動して下記のコマンドを実行する
```
pyenv local 3.12.10
```
* WSLで下記のコマンドを実行する
```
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