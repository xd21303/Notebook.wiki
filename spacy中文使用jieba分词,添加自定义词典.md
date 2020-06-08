spacy 安装位置

./spacy/lang/zh/__init__.py

第17行

```python
def try_jieba_import(use_jieba):
    try:
        import jieba
        jieba.load_userdict('./userdict.txt')
        return jieba
```
