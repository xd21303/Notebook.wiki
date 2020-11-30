```python
input_x['timestamp'] = input_x['datetime'].apply(lambda x:pd.Timestamp(x, tz='Asia/ShangHai').timestamp())
```