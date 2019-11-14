https://vitux.com/install-nfs-server-and-client-on-ubuntu/

https://zhanghongtong.github.io/2019/06/29/Ubuntu%E7%B3%BB%E7%BB%9F%E4%B8%8ANFS%E7%9A%84%E5%AE%89%E8%A3%85%E4%B8%8E%E4%BD%BF%E7%94%A8/

注意no_root_squash，让root用户仍然保持root用户。

默认用户连接进来会变成匿名用户。可以指定匿名用户的uid和gid。anonuid=1000，anongid=1000

```
/media/data/mlflow *(rw,no_root_squash,sync,no_subtree_check)
```