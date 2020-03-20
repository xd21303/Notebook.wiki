# 问题

容器内无法连接数据库，容器外可以。

重建docker容器时报错：
```bash
WARNING: IPv4 forwarding is disabled. Networking will not work.
```

# 解决方法
```bash
vim /etc/sysctl.conf
```
添加如下代码：
```
net.ipv4.ip_forward=1
```
重启network服务
```bash
systemctl restart network
```

查看是否修改成功
```bash
sysctl net.ipv4.ip_forward
```

如果返回为“net.ipv4.ip_forward = 1”则表示成功了。

这时，重启容器即可。

[参考](https://blog.csdn.net/weiguang1017/article/details/76212203)
