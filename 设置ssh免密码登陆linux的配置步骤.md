1、客户端生成密钥
```bash
ssh-keygen -t rsa
```
生成"~/.ssh/id_rsa"文件

2、将密钥文件拷贝到服务端。
```bash
scp ~/.ssh/id_rsa.pub root@192.168.83.11:~/.ssh
```

3、将公钥追加到授权KEY里面
```bash
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
如果远程服务器上已经存在 '~/.ssh/authorized_keys' 文件，那么需要编辑服务器上'~/.ssh/authorized_keys'文件，将客户端机器上的"id_rsa.pub"文件内容追加到"~/.ssh/authorized_keys"文件中。

4、客户端设置"~/.ssh/config" 文件
```bash
Host 60.60.60.72
  user root
  IdentityFile ~/.ssh/id_ras
```