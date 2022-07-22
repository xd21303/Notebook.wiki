```bash
ps -ef | grep short_poi/main.py | grep -v grep | awk '{print $2}' | xargs kill -9
```