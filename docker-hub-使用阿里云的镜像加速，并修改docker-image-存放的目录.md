您可以通过修改daemon配置文件/etc/docker/daemon.json来使用加速器

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://ax25sggb.mirror.aliyuncs.com"],
  "graph": "/new-path/docker"
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```