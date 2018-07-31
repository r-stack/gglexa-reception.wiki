[BME680用のライブラリ](https://github.com/pimoroni/bme680)を動作させるのにいろいろ大変だったので、他利用しそうなものも含めて環境を準備しておいた。  
pyenv/virtualenvを利用するとBME680のライブラリがうまく動かないので、システムのpython2かpython3を直接使う想定。

一度作れば、他SDへのコピー手順で増殖できる(要USBカードライター/7～8分)

### pip/pip3とbme680, bluepy, boto3 およびそれらの依存物のインストール

```bash
curl https://get.pimoroni.com/i2c | sudo bash
sudo reboot
sudo apt-get install -y git gcc make openssl libssl-dev libbz2-dev libreadline-dev libsqlite3-dev libglib2.0-dev
sudo apt-get install -y python-pip python3-pip python-smbus python3-smbus
sudo pip install bme680 bluepy boto3
sudo pip3 install bme680 bluepy boto3
```

### node10、pigpioとgoogle-home-notifier用の依存物のインストール

```bash
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y git-core libnss-mdns libavahi-compat-libdnssd-dev pigpio
```

> `google-home-notifier`はラズパイだとソースを修正しないと動かないので、`npm install`したあとに`node_modules`の中をイジる必要がある。

### 他のSDカードへのコピー手順(直接クローンの場合)

予め`lsblk`でSDカードの名前を調べておく。  
おそらく`sda`だが、`sdb`の場合などもあるのでその場合は読み替える。

```bash
git clone https://github.com/billw2/rpi-clone.git 
cd rpi-clone
sudo cp rpi-clone rpi-clone-setup /usr/local/sbin
cd ..
rm -rf rpi-clone

sudo rpi-clone sda -f
```

### 他のSDカードへのコピー手順(IMGバックアップの場合)

一度パーティション2を定義し直して、セクターの最後を少し余裕のある位置にする。  
これにより、同じサイズでもちょっとだけ小さいコピー先のSDによるトラブルなどを防げる。

*fdiskなら

```bash
sudo fdisk /dev/mmcblk0
  Command: p            # mmcblk0p2のSTARTを控える
  Command: d            # パーティションを一旦削除する
  Partition number: 2   # mmcblk0p2を選択する
  Command: n            # 新しいパーティションを定義し直す
  Partition type: p     # プライマリー
  Partition number: 2   # 2を作り直す
  First sector: 98304   # 控えておいたmmcblk0p2のSTART
  Last sector: +7G      # パーティション1を含めて、コピー先のSDよりも余裕のあるサイズを定義する
  Command: w            # セーブする
sudo reboot
```
> Partition #2 contains a ext4 signature. Do you want to remove the signature? が出た場合は`NO`にする。

* partedなら

```
sudo parted 
  > resizepart 2 95%
  Warning: Shrinking a partition can cause data loss, are you sure you want to continue? Yes/No?
  > yes
  
  > quit
```



あとは`win32diskimager`で`Read Only Allocated Partisions`にチェックしてimgを吸い出せばOK。
Etcherなどで焼き直すことができる。