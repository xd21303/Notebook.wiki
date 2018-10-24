增加或修改~/.pip/pip.conf文件
```
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
extra-index-url= http://60.60.60.70:3141/simple
[install]
trusted-host=60.60.60.70
```
extra-index-url用于添加私有源，并将其设为信任源。

```bash
pip install xxx -i https://pypi.python.org/simple
```
从指定的源安装。 [https://pypi.python.org/simple](https://pypi.python.org/simple)为官方源。