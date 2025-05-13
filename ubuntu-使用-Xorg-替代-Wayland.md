编辑 GDM3 配置文件：
```bash
sudo nano /etc/gdm3/custom.conf
```
取消注释并修改为：
```ini
[daemon]
WaylandEnable=false
```
重启 GDM3 服务：
```bash
sudo systemctl restart gdm3
```