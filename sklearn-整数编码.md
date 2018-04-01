```
a = np.array(['male','male','female','null'])

from sklearn.preprocessing import LabelEncoder

b = LabelEncoder()
c=b.fit_transform(a.reshape(4,1))
print(c)

[1 1 0 2]
```