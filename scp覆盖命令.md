本地的/home/hadoop/hadoop-2.7.7 文件夹复制到另一条服务器下的/home/hadoop/ 下。

如下命令不会覆盖目标地址的同名文件夹
```
scp -r /home/hadoop/hadoop-2.7.7/ root@node1:/home/hadoop/hadoop-2.7.7
```
使用以下命令可覆盖。
```
scp -r /home/hadoop/hadoop-2.7.7/    root@node1:/home/hadoop/
```

也即是说，文件夹名称相同的情况下，scp不会覆盖。将文件夹拷贝至上一目录就会覆盖。

参考[https://my.oschina.net/u/2842177/blog/3079806](https://my.oschina.net/u/2842177/blog/3079806)