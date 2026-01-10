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
如果远程服务器上已经存在~/.ssh/authorized_keys文件，那么需要编辑服务器上~/.ssh/authorized_keys文件，将客户端机器上的id_rsa.pub文件内容追加到~/.ssh/authorized_keys文件中。

4、客户端设置"~/.ssh/config" 文件
```bash
Host 60.60.60.72
  user root
  IdentityFile ~/.ssh/id_rsa
```

Windows下也可以用~/.ssh/id_rsa的路径写法，也可以用引号括起来"~/.ssh/id_rsa"

权限要求

SSH 公钥认证要求以下权限设置：

‌/root 目录权限‌：必须是 755 或 700，不能是 777 或其他宽松权限

‌/root/.ssh 目录权限‌：必须是 700 (drwx------)

‌authorized_keys 文件权限‌：必须是 600 (-rw-------)

Windows下，该文件的权限也只能给当前用户，不能有多个用户共享。

可通过日志查看登录保存信息  cat /var/log/auth.log