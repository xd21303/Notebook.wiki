```sql
from_unixtime(unix_timestamp(a .call_start_time, 'yyyy-MM-dd HH:mm:ss'), 'yyyyMMdd')
```
先转换成unix_timestamp，再转换回来。
```sql
unix_timestamp('2019-01-22 12:07:00')

to_unix_timestamp('2019-01-22 12:07:00')
```

to_unix_timestamp 同 unix_timestamp