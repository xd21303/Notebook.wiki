查看服务状态
```bash
service --status-all
```

设置服务开机启动
```bash
sudo systemctl enable *.service
```

询服务是否开机启动
```bash
sudo systemctl is-enabled servicename.service
```

systemctl disable *.service #取消开机运行

systemctl start *.service #启动服务

systemctl stop *.service #停止服务

systemctl restart *.service #重启服务

systemctl reload *.service #重新加载服务配置文件

systemctl status *.service #查询服务运行状态