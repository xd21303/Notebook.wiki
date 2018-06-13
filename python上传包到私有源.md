新增~/.pypirc文件。

```
[distutils]
index-servers =
  internal

[internal]
repository: http://60.60.60.70:3141
username: admin
password: password
```

在源代码文件夹下新增setup.py

```python
from setuptools import setup,find_packages

setup(
    name="k2tf",
    packages=find_packages(),
    version='1.0.0',
    description="keras model to tensorflow",
    author="Amir H. Abdi",
    author_email='unknown@unknown.com',
    url="https://github.com/amir-abdi/keras_to_tensorflow",
    download_url='https://github.com/amir-abdi/keras_to_tensorflow/blob/master/keras_to_tensorflow.py',
    keywords=['keras', 'tensorflow', 'model'],
    classifiers=[],
    entry_points={
        'console_scripts': [
        'command1 = advisorhelper.cmdline:execute'
        'command2 = adviserserver.create_algorithm:run',
        'command3 = adviserserver.run_algorithm:run'
    ]
    },
    install_requires=[
        'argparse',
    ]
)
```

上传包到私有源

```bash
python setup.py sdist upload -r internal
```

上传之前可以做一个检查

```bash
python setup.py sdist
```