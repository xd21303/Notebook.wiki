```sql
from_unixtime(unix_timestamp(a .call_start_time, 'yyyy-MM-dd HH:mm:ss'), 'yyyyMMdd')
```
先转换成unix_timestamp，再转换回来。