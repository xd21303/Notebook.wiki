# 进行设置
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0

# 查看设置
sysctl -a | grep kernel.apparmor_restrict_unprivileged_userns


# 重启docker服务
systemctl --user restart docker-desktop