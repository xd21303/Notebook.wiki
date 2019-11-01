```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 871920D1991BC93C
```

如果出现连接超时的错误，可以去keyserver.ubuntu.com的首页搜索对应的public key

key前要加“0x”才能搜索出来。如“0x871920D1991BC93C”。

复制到文件中，使用命令apt-key add <filename>,添加这个key

