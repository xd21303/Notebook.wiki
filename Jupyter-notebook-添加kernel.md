/opt/anaconda3/share/jupyter/kernels  下 新建一个文件夹,
从别的kernel拷贝kernel.json

```json
{
 "argv": [
  "/home/frank/tensorflow/bin/python",
  "-m",
  "ipykernel_launcher",
  "-f",
  "{connection_file}"
 ],
 "display_name": "TensorFlow Python 3",
 "language": "python"
}
```

如果现在想将virtualenv安装的虚拟环境添加至jupyter中

使用 activate 命令激活虚拟环境

输入 pip install ipykernel

然后输入 python -m ipykernel install --user