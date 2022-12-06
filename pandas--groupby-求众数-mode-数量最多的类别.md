参考[Dataframe求众数的解决方法](https://blog.csdn.net/u012735708/article/details/84542326)

有几种方法：

1、pandas value_counts 推荐此方法

```python
import pandas as pd
lambda x: x.value_counts().index[0]]
```

2、pd.Series.mode 如果有多个众数，会返回一个列表。

```python
import pandas as pd
pd.Series.mode
```

3、statistics.mode
```python
import statistics
statistics.mode
```
4、scipy.stats.mode 和pd.Series.mode是一样的
```python
import scipy
scipy.stats.mode(keepdims=False)
```

5、collections.Counter.most_common

```python
from collections import Counter
lambda x: Counter(x).most_common(1)[0][0]
```