# 方法一
notebook中有效
```
import tensorflow as tf
tf.get_logger().setLevel('ERROR')
```

# 方法二

notebook中无效

TF_CPP_MIN_LOG_LEVEL = 1 //默认设置，为显示所有信息

TF_CPP_MIN_LOG_LEVEL = 2 //只显示error和warining信息

TF_CPP_MIN_LOG_LEVEL = 3 //只显示error信息
```
impot os
os.environ["TF_CPP_MIN_LOG_LEVEL"] = "2"
```