```python
def StrOfSize(size):
    '''
    auth: wangshengke@kedacom.com ；科达柯大侠
    递归实现，精确为最大单位值 + 小数点后三位
    '''
    def strofsize(integer, remainder, level):
        if integer >= 1024:
            remainder = integer % 1024
            integer //= 1024
            level += 1
            return strofsize(integer, remainder, level)
        else:
            return integer, remainder, level

    units = ['B', 'KB', 'MB', 'GB', 'TB', 'PB']
    integer, remainder, level = strofsize(size, 0, 0)
    if level+1 > len(units):
        level = -1
    return ( '{}.{:>03d} {}'.format(integer, remainder, units[level]) )
```

```python
print(StrOfSize(11923))
print(StrOfSize(5463443))
print(StrOfSize(97736213623))
```
输出结果
```python
11.659 KB
5.215 MB
91.024 GB
```

参考 [https://blog.csdn.net/wskzgz/article/details/99293181](https://blog.csdn.net/wskzgz/article/details/99293181)