## 1、sklearn
```python
import numpy as np
from sklearn.preprocessing import OneHotEncoder

c = np.array([1, 1, 0, 2])
onehot_encoder = OneHotEncoder(sparse=False)  # 必须False
onehot_encoded = onehot_encoder.fit_transform(c.reshape(len(c), 1))
print(onehot_encoded)
```
```
[[0. 1. 0.]
 [0. 1. 0.]
 [1. 0. 0.]
 [0. 0. 1.]]
```

```python
>>> le = preprocessing.LabelEncoder()  
>>> le.fit(["paris", "paris", "tokyo", "amsterdam"])  
LabelEncoder()  
>>> list(le.classes_)  
['amsterdam', 'paris', 'tokyo']  
>>> le.transform(["tokyo", "tokyo", "paris"])  
array([2, 2, 1])  
>>> list(le.inverse_transform([2, 2, 1]))  
['tokyo', 'tokyo', 'paris'] 
```

1、新建一个OneHotEncoder
2、fit
3、transform 字符转化为数字
4、inverse_transform 反编码，数字转化为字符


## 2、keras
```python
from keras.utils import to_categorical

encoded = to_categorical(c)
print(encoded)

[[0. 1. 0.]
 [0. 1. 0.]
 [1. 0. 0.]
 [0. 0. 1.]]
```
## 3 、pandas
```python
c = np.array([1, 1, 0, 2])
c = pd.get_dummies(c)
print(np.array(c))

[[0 1 0]
 [0 1 0]
 [1 0 0]
 [0 0 1]]
```
注意，这个是int型，前面两个都是float型