使用https://freemedium.vip/ 打开文章连接，另存为，全部网页。

在文件夹中找到saved_resource.html，编辑html内容，找到

```html
<script>self.__next_f.push([1, "9:null\n"])</script>
```

将其删除，这样网页就能正常显示了。

# 官网直接保存的文章

找到

```html
<script>window.__GRAPHQL_URI__ = "https://medium.com/_/graphql"</script>
```

删除即可。