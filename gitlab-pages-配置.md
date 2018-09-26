1、修改gitlab.rb文件。
```bash
vim /etc/gitlab/gitlab.rb
```
2、加入两条指令，开启pages。url域名可自由定义。
```reStructuredText
pages_external_url "http://dfc.com"
gitlab_pages['enable'] = true
```
3、在gitlab项目设置中，找到pages的设置页面。找到pages的网址：
例如
```reStructuredText
http://machinelearning.dfc.com/health_model_py
```
4、将域名的实际IP加入访问pages机器的hosts文件。
```bash
sudo vim /etc/hosts
```
```reStructuredText
80.80.80.229    machinelearning.dfc.com
```
5、在浏览器中访问pages页面。可根据实际情况添加端口号。
```reStructuredText
http://machinelearning.dfc.com:8091/health_model_py/
```