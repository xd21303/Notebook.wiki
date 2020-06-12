配置文件在~/.ngrok2/ngrok.yml

```yml
authtoken: ********************************
tunnels:
  tunnel1:
    proto: http
    addr: 5000
    bind_tls: false
  tunnel2:
    proto: http
    addr: 5001
    bind_tls: false
```

启动
```bash
ngrok start tunnel1 tunnel2
```