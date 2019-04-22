删除名称为none的image

```bash
sudo docker rmi $(sudo docker images -f "dangling=true" -q)
```