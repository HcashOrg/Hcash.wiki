#build on MacOS


install homebrew
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

```
brew update
sudo xcode-select --install
sudo xcodebuild -license accept
brew install cmake
brew install git
brew link --overwrite git
brew install boost@1.57
brew install autoconf
```
download code
```
git clone https://github.com/HcashOrg/Hcash.git --recursive
cd ./Hcash
git submodule update --init --recursive
```
building openssl
```
cd dependence/openssl1.0.2/
./config
make -j
sudo make install
```

building miniupnp
```
cd ../miniupnp/miniupnpc
cmake .
make
```
building leveldb
```
cd ../../leveldb
chmod u+x build_detect_platform
make
```
building berkeleyDB
```
cd ../db-5.3.28.NC/build_unix/
chmod u+x ../dist/configure
../dist/configure --enable-cxx
make -j
```
if build error see https://lists.freebsd.org/pipermail/freebsd-current/2012-May/033615.html
