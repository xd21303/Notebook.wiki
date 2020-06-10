默认情况下Docker的存放位置为：/var/lib/docker

首先停掉Docker服务：

```bash
service docker stop
```

然后移动整个/var/lib/docker目录到目的路径：

```bash
mv /var/lib/docker /home/data/
ln -s /home/data/docker /var/lib/
```