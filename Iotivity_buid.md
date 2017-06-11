#
# How to build IoTivity on Ubuntu and Debian
#

# 1. 빌드 패키지 설치]
## 1.1. 단계별 패키지 설치
sudo apt-get update
sudo apt-get --yes install git
sudo apt-get --yes install scons
sudo apt-get --yes install build-essential g++
sudo apt-get --yes install python-dev autotools-dev libicu-dev build-essential libbz2-dev
sudo apt-get --yes install pkg-config
sudo apt-get --yes install uuid-dev
sudo apt-get --yes install libglib2.0-dev
sudo apt-get --yes install sqlite3 libsqlite3-dev
sudo apt-get --yes install dh-autoreconf
sudo apt-get --yes install libcurl4-openssl-dev
sudo apt-get --yes install doxygen

## 1.2. 빠른 패키지 설치
sudo apt-get update
sudo apt-get --yes install git scons build-essential g++ python-dev autotools-dev libicu-dev build-essential libbz2-dev pkg-config uuid-dev libglib2.0-dev sqlite3 libsqlite3-dev dh-autoreconf libcurl4-openssl-dev doxygen

# 2. boost C++ Library 빌드
mkdir ~/boost_1_64
cd ~/boost_1_64
wget https://dl.bintray.com/boostorg/release/1.64.0/source/boost_1_64_0.tar.gz
tar xzvf boost_1_64_0.tar.gz
cd boost_1_64_0
./bootstrap.sh --with-libraries=system,filesystem,date_time,thread,regex,log,iostreams,program_options --prefix=/usr/local
sudo ./b2 install

# 3. iotivity 빌드
## 3.1. git clone
mkdir ~/git
cd ~/git
git clone https://github.com/iotivity/iotivity.git

## 3.2. 의존 모듈들 clone
cd iotivity
git clone https://github.com/01org/tinycbor.git extlibs/tinycbor/tinycbor -b v0.4.1
git clone https://github.com/ARMmbed/mbedtls.git extlibs/mbedtls/mbedtls -b mbedtls-2.4.0

## 3.3. x86에서 빌드 
scons

## 3.4. ARM 계열(Raspberry Pi 2/3)에서 빌드
scons TARGET_ARCH=arm