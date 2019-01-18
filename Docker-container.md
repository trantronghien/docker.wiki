## Copy file Từ docker container qua local
```
docker cp <container-name>:/<file-name> <patch local copy> 
ex:
docker cp ubuntu-test:/hien.txt C:
```
## Copy file Từ Local -> docker container
```
docker cp <patch local copy> <container-name>:/<file-name>

ex: docker cp ./anlys.txt ubuntu-test:/
```

## Truy cập vào container
```
docker exec -it <container-name> <cmd>
ex: docker exec -it ubuntu-test /bin/bash or docker exec -it ubuntu-test npm start
```

## xem list container 
```
chạy background:   docker ps 
tất cả:   docker ps -a
```
## start/stop container 
```
docker start/stop <container name or id container>
```
## Xóa container
```
docker rm <container name or id container>
```