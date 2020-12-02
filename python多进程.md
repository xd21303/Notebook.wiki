主进程执行结束，子进程还没来得及执行就被关掉。
```python
import multiprocessing
processnum = 8
processpool = multiprocessing.Pool(processnum)
processpool.apply_async(rtml.calculate, (dbinfo, app.ModelType.health))
```