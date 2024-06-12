# 方法一（推荐）

如果现在想将virtualenv安装的虚拟环境添加至jupyter中

使用 activate 命令激活虚拟环境

输入
```bash
pip install ipykernel
```

然后输入 
```bash
python -m ipykernel install --user --name kernelname
```

可以添加命令 --name kernelname 为kernel指定名字

### 查看jupyter notebook kernel

使用命令jupyter kernelspec list可以查看当前的kernel

### 删除notebook kernel

使用命令jupyter kernelspec remove kernelname

# 方法二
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