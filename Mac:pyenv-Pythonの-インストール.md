# MacOSでpyenv/Pythonをインストールする手順を説明する
## STEP 1: pyenvのインストール
* ターミナルを起動して下記のコマンドを実行する（1〜2時間がかかることもあります。）
```
brew install xz
brew install pyenv 

```
* ターミナルで下記のコマンドを実行して，出力を確認する
```
echo $SHELL
```
* 出力に従って下記のように下記のコマンドを出力する
  * /usr/local/bin/zsh、/bin/zshの場合
   ```
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
   echo 'eval "$(pyenv init -)"' >> ~/.zshrc

   source ~/.zshrc
   ```
  * /usr/local/bin/bash、/bin/bashの場合
   ```
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
   echo 'eval "$(pyenv init -)"' >> ~/.bash_profile

   source ~/.bash_profile
   ```

## STEP 2: Pythonのインストール
* ターミナルを起動して下記のコマンドを実行する
```
pyenv install 3.12.10
```
* ターミナルで下記のコマンドを実行する
```
pyenv versions
```
* 下記のように表示されたらインストール成功
```
* system
  3.12.10 (set by /Users/tksakaki/.python-version)
```

## STEP 3: jupyterlabのインストール
* ターミナルを起動して下記のコマンドを実行する
```
pyenv local 3.12.10
```
* ターミナルで下記のコマンドを実行する
```
pip install jupyterlab
```
* ターミナルで下記のコマンドを実行し，ブラウザでjupyterlabが起動することを確認する
```
jupyter-lab
```

## STEP 4: 講義環境の準備
* ターミナルを起動して下記のコマンドを実行する
```
brew install dlib cmake
pip install face_recognition
```