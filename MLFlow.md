设置MLFLOW_TRACKING_URI环境变量

# 一、训练
```bash
mlflow run . -P alpha=0.5 --experiment-name dfc
```

# 二、服务

## docker服务

根据生成的id，build docker
```bash
mlflow models build-docker -m runs:/4af5372533894f76903bc045d8d3adb4/model -n model-serve
```

运行docker
```
docker run -p 5001:8080 "model-serve"
```

## 虚拟环境服务

注意训练时用docker的，生成模型文件的root权限问题。
```
mlflow models serve -m runs:/4af5372533894f76903bc045d8d3adb4/model --port 5001
```

# 三、预测
```
curl http://127.0.0.1:5001/invocations -H 'Content-Type: application/json' -d '{
    "data": [[7,0.27,0.36,20.7,0.045,45,170,1.001,3,0.45,8.8]]
}'
```