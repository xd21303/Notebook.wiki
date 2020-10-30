启动docker服务
```
systemctl start docker
```

设置开机启动
```
systemctl enable docker
```


若无法启动，检查是否有手动dockerd的进程。
杀死dockerd重启。
```
rm -rf /var/run/docker.sock
```