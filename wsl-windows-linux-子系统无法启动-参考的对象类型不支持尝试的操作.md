wsl2对vpn的支持有问题

临时解决方案

管理员权限powershell执行
```
netsh winsock reset
```

长期解决的方案

下载NoLsp.exe

https://link.zhihu.com/?target=https%3A//pan.baidu.com/s/1bVZ0OXZPxEt8l1IHYaFK3A

提取码：vjge

```
NoLsp.exe C:\windows\system32\wsl.exe
```




参考

https://zhuanlan.zhihu.com/p/151392411

https://www.cnblogs.com/greenpepper/p/14396961.html
