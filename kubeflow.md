安装vagrant和virtualbox。

使用minikf，到vagrant目录下运行

```
vagrant init arrikto/minikf # 首次
vagrant up
```

更新

```
vagrant box update
```

进入虚拟机

```
vagrant ssh
```


访问http://10.10.10.10/ ，启动kubeflow。
