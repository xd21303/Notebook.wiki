把本地文件local_file 传到远程服务器 
```
scp -option local_file remote_username@remote_ip:remote_folder
```
* local_file 待传文件  
* remote_username服务器帐户名  
* remote_ip服务器IP  
* remote_folder将待传文件放到服务器这个文件夹

其中-option参数可以参考： 
-v ： 显示进度，可以用来查看连接、认证或是配置错误  
-r ： 赋值目录  
-C ：使能压缩选项  
-P ：选择端口  
-4 ： 强行使用 IPV4 地址  
-6 ： 强行使用 IPV6 地址  
 
把服务器中file文件传到本地目录
```bash
scp remote_username@remote_ip:remote_folder/file local_folder
```
