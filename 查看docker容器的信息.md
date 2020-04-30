```bash
docker inspect container_name
```

结果返回json

查看某个key下的value，例如创建时间'Created'
```bash
docker inspect container_name -f {{'.Created'}}
```

参考[https://blog.csdn.net/boling_cavalry/article/details/80215214](https://blog.csdn.net/boling_cavalry/article/details/80215214)