[https://docs.docker.com/config/daemon/systemd/](https://docs.docker.com/config/daemon/systemd/)


创建一个文件夹
```bash
sudo mkdir /etc/systemd/system/docker.service.d
```
创建文件
```bash
sudo vim /etc/systemd/system/docker.service.d/http-proxy.conf
```
文件内容
```
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:80/"
Environment="NO_PROXY=localhost,127.0.0.0/8,docker-registry.somecorporation.com"
```
使设置生效
```bash
sudo systemctl daemon-reload
```
重启docker
```
sudo systemctl restart docker
```
检查设置是否正确
```
systemctl show --property=Environment docker
```