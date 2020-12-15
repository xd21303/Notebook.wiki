data按datetime截取，其中datetime在data2中

```python
data[data['datetime'].isin(data2['datetime'])]
```