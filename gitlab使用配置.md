先到git官网下载最新git版本并安装。

windows上可以使用git gui来查看和生成 ssh key。

linux上看是否有已生成的key
```bash
cat ~/.ssh/id_rsa.pub
```
生成新的key
```
ssh-keygen -t rsa -C "dfc@ml.com" -b 4096
```
将~/.ssh/id_rsa.pub内容复制到gitlab里，添加SSH key。 
 
修改/etc/hosts文件。添加
```
60.60.60.70     gitlab.dfc.com
```
增加~/.ssh/config文件
```
Host gitlab.dfc.com
#PubkeyAuthentication no
#RSAAuthentication yes
port 2291
IdentityFile ~/.ssh/id_rsa
```
测试
```
ssh -T git@gitlab.dfc.com
```
上传代码时需要表明身份。
```
git config --global user.email dfc@ml.com
```