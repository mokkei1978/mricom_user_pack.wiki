モデル実行とPython解析のためのPCセットアップ
========

以下の作業を各自のPCで行えるようにするためのセットアップ作業。

* Pythonによるデータ解析と描画
* MRI.COMの簡易モデルのコンパイルと実行


必要要件
--------

* Windows PC (おそらくWindows 11が必要？)
* インターネット環境
* [GitHub](https://github.com/) でのアカウント登録

以下の作業で準備するもの

* GitHub
* wsl2 + Debian
* Docker Desktop
* 環境が設定済みのDockerイメージ


## wsl2 のインストール

Windows で PowerShell を管理者権限で起動し、
```powershell
wsl --install
wsl --install -d Debian
```

https://learn.microsoft.com/ja-jp/windows/wsl/install


### 失敗した場合

「wsl : 用語 'wsl' は、コマンドレット、関数...」となってインストールできない場合は以下の手順を試してください。

1. 「Windowsの機能の有効化または無効化」で「Linux 用 Windows サブシステム」をチェックして有効化する
2. \C:\Windows\System32\ にいって、「wsl」をダブルクリックで実行する
3. `wsl --install -d Debian`


## Debian の初期設定

Windowsアプリから「Debian」を起動。ユーザー名とPWを適当に設定する。その後で
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install git emacs
```


## Docker Desktop のインストール

1. https://www.docker.com/ja-jp/ にいく。GitHubアカウントで登録できる。
2. Docker Desktop を Windows にインストール
3. Debianを起動して
```bash
docker pull mokkei1978/mxe-base:latest
```
4. Docker imageがダウンロードされていることを確かめる
```bash
docker images
```

参考
* [Docker Desktop WSL 2 backend on Windows](https://docs.docker.com/desktop/features/wsl/)
* [dockerコマンドでpermission deniedが発生する時の対処](https://zenn.dev/botamotch/scraps/43f6b5e560137f)


## GitHub への SSHキー登録

GitHub でソースコードを共有するための準備。

1. Debianで
```bash
ssh-keygen  #- 何か聞かれるが全てエンターを押す
cat .ssh/id_rsa.pub  #- 表示される文字列をメモ帳などにコピーしておく
```
2. https://github.com/ にアクセス
3. 右上のアイコンから「Settings」→「SSH and GPG keys」→「New SSH key」をクリックする
4. Titleは適当に入力、Keyに先ほどコピーした文字列を入力して「Add SSH key」をクリックする


## 作業用 Docker イメージの作成

Windows で Docker Desktop を起動してからDebianで作業する。

```bash
git clone git@github.com:mokkei1978/mxe-docker.git
cd mxe-docker/emacs
sh build_image.sh
docker images
```
以下のような表示が出ればまずは成功。
> REPOSITORY            TAG
> mxe-base              emacs

```bash
cd ../sandbox
sh build_image.sh
docker images
```
以下のような表示が出れば成功。
> REPOSITORY            TAG
> sandbox               [ユーザー名]


## 作業用 Docker コンテナの起動

同じディレクトリで
```bash
sh run_docker.sh
```
ターミナルのプロンプトが赤くなると成功。Dockerコンテナ（仮想マシン）に入っている。


## 作業用 Docker コンテナの終了

```bash
exit  # Dockerコンテナから抜け出す
docker ps  #- 起動中のDockerコンテナの表示。「sandbox」という名前のコンテナがあるはず
docker stop sandbox
docker ps  #- 起動中のコンテナはないはず。
```


## python のテスト実行

貼付の map_brank.py を python 実行する。3つのマシンでいったりきたりするのでややこしい。

1. Windowsでファイルを保存
2. Debianで Windows領域 /mnt/c/Users/... から ~/sandbox/ にファイルをコピー
3. Dockerコンテナ内で
```bash
cd sandbox
python map_brank.py
```
4. Debianで ~/sandbox/temp.png を Windows領域にコピー
5. Windows で図ファイルを見る

終わったら、Dockerコンテナを終了するか、Docker Desktop自体を終了する(右下のアイコンから「quit...」)。
