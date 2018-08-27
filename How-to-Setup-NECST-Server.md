# これは何か
NECST の開発/動作試験などを行うために、NECST Server をセットアップする手順をまとめる。

# 概要
インストールするものは以下の通り
- Ubuntu 16.04 LTS または Ubuntu 18.04 LTS
- anaconda3-4.4.0 (python 3.6.1)
- ROS (kinetic または melodic)

# 手順
## 1. インストールメディアの取得
- [Ubuntu 公式ページ](https://www.ubuntu.com/) へアクセスし、ISO ファイルを取得します
  - version : 16.04 LTS または 18.04 LTS
  - type : Server

## 2. OS のインストール
- DVD ドライブを接続し、メディアを入れて起動する
  - EFI Shell が起動した場合 :  exit[enter]
- 何を起動するか選択する画面
  - "Install Ubuntu Server" を選択
- Select a Language : 
  - "English - English" を選択
- Select your location : 
  - "United States" を選択
- Configure the keyboard
  - Detect keyboard layout?  --  "no" を選択
  - "Japanese - Japanese" を選択
- Configure the network :
  - Hostname -- "necst1" を入力 (適切に変えてください)
- Set up users and passwords :
  - Full name -- necst
  - Username -- necst
  - password -- (パスワードを入れてください)
- Encript your home directory?  -- "no"
- Configure the clock :
  - Time zone -- (default を設定 : あとで UTC を選択するので何でも良い)
- Partition disks :
  - method -- "Guided - use entire disk and set up LVM"
- UEFI でインストールしますか？ -- yes
- write the changes to disks?  -- yes
- install が開始されるのでしばらく待ちます
- Configure the package manager :
  - HTTP proxy  --  (空欄)
- Configureing tasksel :
  - "No automatic updates"  を選択
- Software selection : 
  - "Manual package selection" を選択
- install が完了し、reboot されます


## 3. 環境のセットアップ
ログインします (necst / パスワード)

### 3.0 setup スクリプトを取得します
- `mkdir ~/git`
- `git clone https://github.com/nanten2/necst.git ~/git/necst`
- ※ git コマンドがない場合は `sudo apt-get install git`

以降は、setup スクリプトを順番に実行して行きます
- `cd ~/git/necst/setup_scripts`

### 3.1 リポジトリの設定、アップデートの適用
`bash 01_add_jp-rep_and_upgrade.sh`
- update/upgrade されたことを確認します
  - `sudo apt-get update`  (出てくる URL が ftp.jaist.ac.jp となっていることを確認します)
  - `sudo apt-get upgrade`  (更新済みなので、すぐに終わるはずです)

### 3.2 SSH サーバーとテキストエディタのインストール
`bash 02_install_ssh_and_editor.sh`
- SSH サーバーが起動したことを確認します :: `ssh localhost`
- 以降、SSH ログイン可能です

### 3.3 時計の設定
`bash 03_set_timezone_utc_and_install_ntp.sh`
- UTC に設定されているか確認 :: `timedatectl`
- NTP サーバーへの接続状況を確認 :: `ntpq -p`

### 3.4 python 関連パッケージのインストール
`bash 04_install_python.sh`

### 3.5 ROS のインストール
`bash 05_install_ros.sh`
- ※ Ubuntu18/melodic の場合は `bash 05_install_ros_melodic.sh`

### 3.6 GUI のインストール
`bash 06_install_gui.sh`
- VNC のログインパスワードを設定するように言われるので、パスワードを入力

### 3.7 その他の設定

### 3.7.1 IP アドレスの設定
- 設定の確認 :: `ip a`
  - [実行結果の例](https://gist.github.com/ars096/eacf1b925c9e4d3aeb6d29243adfdd2b#file-gistfile1-txt)
 (インターフェース名 : enp0s31f6)
- IP アドレスなどを設定(Ubuntu16)
  - /etc/network/interfaces を編集します :: `sudo emacs /etc/network/interfaces`
  - 参考: [~/git/necst/config/etc-network-interfaces.nagoya](https://github.com/nanten2/necst/blob/master/config/etc-network-interfaces.nagoya) 
  - 注意: インターフェース名は、`ip a` で調べたものと一致させます
- IP アドレスなどを設定(Ubuntu18)
  - /etc/netplan/01-netcfg.yaml を編集します :: `sudo emacs /etc/netplan/01-netcfg.yaml`
  - 参考: [~/git/necst/config/01-netcfg.yaml](https://github.com/nanten2/necst/blob/master/config/01-netcfg.yaml) 
  - /etc/netplan/01-netcfg.yaml がない場合は /etc/netplan/50-cloud-init.yaml を編集
  - 注意: インターフェース名は、`ip a` で調べたものと一致させます
- 計算機を再起動し、設定を反映
  - `sudo reboot`

### 3.7.2 ユーザーの追加
amigos ユーザーを作ります
- `sudo adduser amigos`
  - パスワードを入力して設定


## 4. NECST のインストール
amigos でログインします

### 4.0 setup スクリプトを取得します
- `mkdir ~/git`
- `git clone https://github.com/nanten2/necst.git ~/git/necst`

以降は、setup スクリプトを順番に実行して行きます
- `cd ~/git/necst/setup_scripts`


### 4.1 amigos アカウントの設定
`bash 11_setup_account.sh`
- VNC のログインパスワードを設定するように言われるので、パスワードを入力
- ※ Ubuntu18/melodic の場合は `bash 11_setup_account_melodic.sh`

### 4.2 python / anaconda をインストール
`bash 12_install_anaconda.sh`


### 4.3 NECST をセットアップ
- path を通す
`source ~/.bashrc`
- セットアップ
`bash 13_setup_necst.sh`
- 再び path を通す
`source ~/.bashrc`

### 4.4 NECST を起動する
- 端末 1 : 
  - `roscore`
- 端末 2 :
  - ipython
  - $`import ROS_controller`
  - $`con = ROS_controller.controller()`

### 4.5 ROS monitor のセットアップ
`bash 14_setup_monitor.sh`
- もし、pip が入ってない場合は necst ユーザーで sudo apt install python-pip を実行する

### 4.6 Monitor を起動する
- monitor.js に書かれている IP アドレス(デフォルト:192.168.100.236) を仮想マシンの IP アドレスに変更する(1 箇所のみ)
　　- `emacs ~/ros/src/necst-monitor/contents/monitor.js `
- 端末 3 :
  - roslaunch necst-monitor monitor.launch
- web で「自身の IP アドレス:8000 」で検索 (例 : 192.168.100.236:8000)
- 無事に表示されれば成功

## 5. 開発者のためのセットアップ
開発環境用にセットアップする場合は、下記も行います。

### 5.1 git の設定
git にユーザー情報を登録します
- `git config --global user.email "xxx@a.phys.nagoya-u.ac.jp"`
- `git config --global user.name "Name"

ユーザー名とパスワードを登録しておくと便利です
- Github にログインし、Setting ページから、Developer settings / Personal access tokens へ進み、Generate new token を押してtokenを発行する
- ~/.netrc というファイルを作って、次のように編集
  - `machine github.com`
  - `login {githubのusername}`
  - `password {生成した token}`