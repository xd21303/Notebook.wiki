删除用户目录下的.docker文件夹。


# 进行设置

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
sudo sysctl -w kernel.apparmor_restrict_unprivileged_unconfined=0
```

# 查看设置

```bash
sysctl -a | grep kernel.apparmor_restrict_unprivileged_userns
```


# 重启docker服务

```bash
systemctl --user restart docker-desktop
```