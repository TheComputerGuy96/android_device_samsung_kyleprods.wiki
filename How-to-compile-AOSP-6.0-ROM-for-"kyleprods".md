An Ubuntu 14.04 setup is recommended. The following command should be used to install required packages:
```
sudo apt-get update
sudo apt-get install git bison build-essential curl flex gnupg gperf libesd0-dev liblz4-tool libncurses5-dev libxml2 libxml2-utils lzop openjdk-7-jdk openjdk-7-jre pngcrush schedtool squashfs-tools xsltproc zip zlib1g-dev g++-multilib gcc-multilib lib32ncurses5-dev lib32readline-gplv2-dev lib32z1-dev
```
The repo command should also be downloaded and installed:
```
sudo wget https://storage.googleapis.com/git-repo-downloads/repo -O /usr/local/bin/repo
```
Then in the desired directory, initialize the git repositories:
```
repo init -u https://github.com/TheComputerGuy96/android.git -b aosp-6.0
```
Do a repo sync to download all the sources:
```
repo sync
```
Then extract proprietary libraries and apply patches:
```
chmod +x device/samsung/kyleprods/patch
device/samsung/kyleprods/patch
patch -p1 < device/samsung/kyleprods/AOSP\ 6.0\ patches.diff
patch -p1 < device/samsung/kyleprods/misc/*.patch
```
Finally, build the ROM:
```
. build/envsetup.sh
brunch kyleprods
```