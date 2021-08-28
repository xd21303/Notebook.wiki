# oracle jdk11 的安装（推荐）
官方下载地址，找到java se 11 （LTS）

[https://www.oracle.com/java/technologies/javase-downloads.html](https://www.oracle.com/java/technologies/javase-downloads.html)

下载Linux x64Debian Package

下载后，给deb文件添加运行权限
```
chmod o+x ./jdk-11.0.12_linux-x64_bin.deb
```
然后安装
```
sudo apt install ./jdk-11.0.12_linux-x64_bin.deb
```
安装的目录在/usr/lib/jvm/jdk-11.0.12

配置JAVA_HOME环境变量，在.bashrc中添加
```
export JAVA_HOME="/usr/lib/jvm/jdk-11.0.12"
export PATH=$JAVA_HOME/bin:$PATH
```

# oracle jdk8 的安装方式
ppa似乎已失效。

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```
若通过代理的方式安装则需要
```
sudo -E add-apt-repository ppa:webupd8team/java
```
java版本切换
```
sudo update-java-alternatives -s java-8-oracle
```
将java8设为默认
```
sudo apt install oracle-java8-set-default
```

