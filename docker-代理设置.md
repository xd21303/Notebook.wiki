https://docs.docker.com/config/daemon/systemd/


/etc/systemd/system/docker.service.d/http-proxy.conf
```
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:80/"
Environment="HTTPS_PROXY=https://proxy.example.com:443/"
```
修改完后 Flush changes:
```
sudo systemctl daemon-reload
```
Restart Docker:
```
sudo systemctl restart docker
```
