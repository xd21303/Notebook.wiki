# ubuntu容器

```bash
sudo docker exec container cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

运行指令来查看时间

```bash
sudo docker exec container date
```

# alpine容器

先安装tzdata

```bash
sudo docker exec container apk add -U tzdata
```

再拷贝时区

```bash
sudo docker exec container cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```
