1、解压xz格式文件
```bash
sudo xz -dk *.xz
```
-d 解压
-k 保存原始压缩文件

2、执行语句
```
cat *.dmp | docker exec -i postgres psql -U postgres
```
-i 后面的postgres 是 postgres容器的名字