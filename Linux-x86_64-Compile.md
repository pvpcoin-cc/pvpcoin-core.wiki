Completed on Ubuntu 18.04 and 16.04.

### Build dependencies
```
sudo apt-get update
sudo apt-get install git curl
sudo apt-get install build-essential libtool autotools-dev automake pkg-config

mkdir -p ~/src && cd ~/src
git clone https://github.com/pvpcoin-cc/pvpcoin-core && cd pvpcoin-core/depends
```
Note: add -jx to the end of make where 'x' is your number of cores... i.e. -j4.
```
make HOST=x86_64-pc-linux-gnu -j4
```

### Build pvpcoin-core
```
cd ~/src/pvpcoin-core/
./autogen.sh
./configure HOST=x86_64-pc-linux-gnu --prefix=`pwd`/depends/x86_64-pc-linux-gnu --enable-static --disable-tests --disable-bench --disable-gui-tests
make clean
make HOST=x86_64-pc-linux-gnu -j4
make install
```

### Strip and package up the release
```
mkdir -p ~/src/releases/x86_64/pvpcoin/pvpcoin-0.12.3.3/bin
cd ~/src/PvPCoin/sourcecode/depends/x86_64-pc-linux-gnu/bin
strip playervsplayercoin*

cp -p playervsplayercoin* ~/src/releases/x86_64/pvpcoin/pvpcoin-0.12.3.3/bin/
cd ~/src/releases/x86_64/pvpcoin/
tar zcvf pvpcoin-0.12.3.3-x86_64-linux-gnu.tar.gz pvpcoin-0.12.3.3/
```
### Now move the .tar.gz to a clean system and the binaries should run self-contained with no needed dependencies once extracted.
```
tar zxvf pvpcoin-0.12.3.3-x86_64-linux-gnu.tar.gz -C ~/
ln -sfn ~/pvpcoin-0.12.3.3/ ~/pvpcoin
```
You'll find the wallet files in ~/pvpcoin/bin/

