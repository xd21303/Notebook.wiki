hive表字段为空
```
a is null
```
hive表字段是''
```
a = ''
```
排除为null和''的情况可以用
```
length(a) != 0
```