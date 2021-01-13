每次操作都需要输入用户名和密码感觉很繁琐，解决方法，在本地的工程文件夹的.git下打开config文件添加：

```text
[credential]
helper = store
```

或者在git bash 中执行：

```bash
git config --global credential.helper store
```

再输入一次用户名密码后就可以保存住了。

参考[https://blog.csdn.net/iev521/article/details/100688353](https://blog.csdn.net/iev521/article/details/100688353)