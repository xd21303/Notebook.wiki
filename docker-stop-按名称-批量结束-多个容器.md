```bash
docker ps|grep 'k8s*'|awk '{print $1}'|xargs docker stop
```