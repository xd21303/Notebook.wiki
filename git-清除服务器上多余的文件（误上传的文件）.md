1、取消所有文件的跟踪。  
2、重新添加所有文件。  
3、提交。  
```bash
git rm -r --cached .
git add .
git commit -m '删除不必要的文件'
```