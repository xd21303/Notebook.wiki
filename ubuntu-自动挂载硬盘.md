在/media下新建文件夹，例如/media/data，设置相应权限。
```
sudo mkdir /media/data
sudo chmod 777 /media/data
```
修改/etc/fstab　文件，增加以下内容。/dev/sda2　对应硬盘分区。
```
/dev/sda2 /media/data ext4 defaults 0 0
```