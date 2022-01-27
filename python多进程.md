主进程执行结束，子进程还没来得及执行就被关掉。
```python
import multiprocessing
processnum = 8
processpool = multiprocessing.Pool(processnum)
processpool.apply_async(rtml.calculate, (dbinfo, app.ModelType.health))
```

python多线程比较适用于IO密集型的程序。对于的确需要并行运行的程序，可以考虑多进程。