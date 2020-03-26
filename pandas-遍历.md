* iterrows(): 按行遍历，将DataFrame的每一行迭代为(index, Series)对，可以通过row[name]对元素进行访问。
* itertuples(): 按行遍历，将DataFrame的每一行迭代为元祖，可以通过row[name]对元素进行访问，比iterrows()效率高。
* iteritems():按列遍历，将DataFrame的每一列迭代为(列名, Series)对，可以通过row[index]对元素进行访问。

# 按行遍历iterrows():
```python
for index, row in df.iterrows():
    print(index) # 输出每行的索引值

# 对于每一行，通过列名name访问对应的元素
for row in df.iterrows():
    print(row['c1'], row['c2']) # 输出每一行
```

# 按行遍历itertuples():
```python
for row in df.itertuples():
    print(getattr(row, 'c1'), getattr(row, 'c2')) # 输出每一行
```

# 按列遍历iteritems():
```python
for index, row in df.iteritems():
    print(index) # 输出列名

for row in df.iteritems():
    print(row[0], row[1], row[2]) # 输出各列
```

参考[https://blog.csdn.net/sinat_29675423/article/details/87972498](https://blog.csdn.net/sinat_29675423/article/details/87972498)