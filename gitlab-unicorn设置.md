进入docker命令行
```
sudo docker exec -it gitlab /bin/bash
```

修改/etc/gitlab/gitlab.rb　文件
```
unicorn['worker_processes'] = 3
unicorn['worker_timeout'] = 60
```

运行命令使得设置生效。
```
sudo gitlab-ctl reconfigure
```