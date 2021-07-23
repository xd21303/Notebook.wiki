1、找到matplotlib安装目录
在python安装目录的site-packages/matplotlib/mpl-data/目录下，
例如：anaconda3/envs/py38/lib/python3.8/site-packages/matplotlib/mpl-data/matplotlibrc

2、修改matplotlibrc配置文件
```
font.family:  sans-serif
font.sans-serif: Microsoft YaHei, DejaVu Sans, Bitstream Vera Sans, Computer Modern Sans Serif, Lucida Grande, Verdana, Geneva, Lucid, Arial, Helvetica, Avant Garde, sans-serif
```
font.sans-serif 列表里的字体为电脑上已安装的字体。

查看已安装的中文字体
```
fc-list :lang=zh
```