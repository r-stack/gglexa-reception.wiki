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

### node10とgoogle-home-notifier用の依存物のインストール

```bash
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y git-core libnss-mdns libavahi-compat-libdnssd-dev
```

> `google-home-notifier`はラズパイだとソースを修正しないと動かないので、`npm install`したあとに`node_modules`の中をイジる必要がある。

### 他のSDカードへのコピー手順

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