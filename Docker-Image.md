## Dockerfile 
```
WORKDIR: Tạo thư mục trong docker container nhảy đến thư mục này khi connect container
ex: WORKDIR /usr/src/app
EXPOSE: cổng mặc định
ex: EXPOSE 8080
VOLUME: 
ex: VOLUME /bin/bash
CMD: dùng để truyền một lệnh của Linux mỗi khi thực hiện khởi tạo một container từ image 
ex: CMD ["curl", "ipinfo.io"]
RUN: Dùng để chạy một lệnh nào đó khi build image
ex: RUN apt-get update
...
```
## Build Image 
```
docker build -f <file-name docker file> -t <image--name> .
ex: docker build -f dockerfiles/Dockerfile.debug -t myapp_debug .
```
## clear file tạm khi build docker image
+ trong quá trình Docker build image mới từ Dockerfile, nó có thể tạo ra các image tạm thời gây rác hệ thống. Để xóa các image tạm này hãy dùng lệnh:
+ `docker image prune`

## Run Image 
```
docker run --name <name container> <image name>

ex: docker run --rm -d -p 3000:3000 docker-express:latest
-p: port
-rm: remove
-d: chạy background
```

## Hiện thị ds image
```
docker images
```
## Hiện thị các thao tác để tạo image hiện tại
`docker history <image_id/name>`

## Hiện thị chi tiết về image hoặc container
`docker inspect <image_id/name>`

## Pull một image từ Docker Hub
```
docker pull {image_name}
```
## xóa Image 
```
docker rmi {image_id/name}
```
## Xóa tất cả 
`docker rmi $(docker images -a -q)`

## Save image thành file .tar
+ khi chúng ta muốn docker image dưới local chúng ta có thể nén nó lại `file .tar` 
```
docker save {image_name} > {/host_path/new_image.tar}
```
## Extract image từ file .tar
`docker load --input {/host_path/new_image.tar}`

## Tạo một image mới từ file .tar
```
cat musashi.tar | docker import - {new_image_name}:latest
```

## Tạo Image từ container đang chạy `commit`
 + tạo image từ container đang chạy và lưu tất cả trạng thái container đang chạy
 `docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]`
 + ex: `docker commit c3f279d17e0a  svendowideit/testimage:version3`
+ **lưu ý:**  
 1. REPOSITORY image commit phải trùng vs REPOSITORY remote 
 2. docker commit <id_image> thì tự động override image cũ 

## Login docker hub
`docker login -u useranme -p password`
