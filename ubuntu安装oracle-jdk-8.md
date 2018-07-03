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