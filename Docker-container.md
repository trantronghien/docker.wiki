## Vòng đời của 1 container
+ Khi 1 docker container runing thì **PID=1** là process chính, nó gắn liền với vòng đời của container
vd: 
```
cmd: 
docker run busybox
# kết quả   STATUS = Exited (0)
CONTAINER ID   IMAGE     COMMAND   CREATED         STATUS                     PORTS     NAMES
974500b6da8e   busybox   "sh"      8 minutes ago   Exited (0) 8 minutes ago             compassionate_galileo
# tại sao mới chạy container thì nó lại kết thúc? vì process chính của container khi run container của busybox thì chỉ chay lệnh shell không có tương tác bởi user nên nó sẽ đóng lại ngay sau đó dẫn đến process chính của container cũng kết thúc process chính kết thúc thì vòng đời của container cũng nó cũng kết thúc
# Khắc phục bằng cách attach vào dòng lệnh shell chính để keep container runing
docker run -it busybox
# thêm tham số -d để ko cần vào dòng lệnh container
docker run -d-it busybox
```
## khởi chạy 1 container
+ khi khởi chạy 1 images thì sẽ tạo ra một container của image đó.
```
docker run -it --name <ten_container> <cmd_container>
or
docker run -p 8080:8671 -d ubuntu /bin/bash
```

+ với ```-d``` container run background 
+ với `-it`  là viết tắt của `--interactive` và `--tty` nó sẽ đưa bạn vào thẳng bên trong vùng chứa, `i` giữ lại một STDIN kể cả khi detach, `-t` Tạo một pseudo-TTY 
+ với `-p <port_host_machine>:<port_run_in_conntainer>` chỉ định port khi run container
+ **Lưu ý**
```
127.0.0.1   - Localhost — chỉ máy nội bộ vi vậy Chỉ chính máy đó
0.0.0.0     - Tất cả các địa chỉ mạng trên máy vì vậy Tất cả thiết bị trong mạng LAN và máy đó
Nên lệnh bind port:  -p 127.0.0.1:980:80 và  (-p 0.0.0.0:980:80 | -p 980:80) là khác nhau
```

### Một số proplem khi run 1 container
+ lệnh **-it** và **-d** này rất hữu ích để duy trì trang thái run của một số container không có tiến trình nào cả. Dẫn đến khi start container nó sẽ end và chuyển về trạng thái `Exited (0)`. Vd: ubuntu hay centos...
+ hoặc là chạy với những bash giúp keep runing container như lệnh `tail` vd: `docker run -d  -p 3000:3000 -v %cd%/:/src nodejs  tail -f /dev/null`

### Dettach và Attach mode container
+ Dettach: có thể hiểu thoát khỏi mode dòng lệnh của container
+ Attach: attach vào container, có thể hiểu vào chế độ dòng lên bên trong container. dùng `docker attach <container_id>`
+ Một số phím tắt qua trọng:
 + Ctrl + D: thoát khỏi dòng lệnh docker container (Dettach), container **sẽ dừng**
 + Ctrl + P + Q: Thoát khỏi dòng lệnh docker container (Dettach), những container **không sẽ dừng**
## xem list container 
```
chạy background:   docker ps 
tất cả:   docker ps -a
```
## Hiện thị chi tiết về image hoặc container
`docker inspect <container_id/container>`

## start/stop container 
```
docker start/stop <container name or id container>
```
## Xóa container
```
docker rm <container name or id container>
or
docker rm -f <container name or id container>
```
+ Xóa tất cả: `docker rm -f $(docker ps -a -q)`
+ với `-f` để xóa container đang chạy

## Xem các thay đổi trên container
``` docker diff {container_name} ```
## Đổi tên
```docker rename {old_container_name} {new_container_name}```


## Copy file Từ docker container qua local
```
docker cp <container-name>:/<file-name> <patch local copy> 
ex:
docker cp ubuntu-test:/hien.txt C:
```
## Copy file Từ Local -> docker container
```
docker cp <patch local copy> <container-name/id>:/<file-name>

ex: docker cp ./anlys.txt ubuntu-test:/
```
+ example copy multi file: `docker cp C:/data/. <container-name/id>:/target`
với lệnh trên ta sẽ copy tất cả file trong `data` folder vào `target` folder trong container và C:/data/. nếu không có dấu `.` phía sau nó copy cả `data` folder => `/target/data`

## Tự động đồng bộ data giữa host và container
```
docker run  -p  <port-local>:<port-container> -d -v <host-path>:<container-path> <image-name>  cmd line ...
-v: volume
-d: background
ex:  docker run  -p  8080:9000 -d -v $(pwd):/var/www/html project/php  php -S 0.0.0.0:9000
```
**==> Lưu ý với đường dẫn hiện tại ở các môi trường:**
+ Windows Command Line (cmd) đường đẫn hiện tại `%cd%`. vd: `docker run --rm -it -v %cd%:/usr/src/project gcc:4.9`
+ PowerShell đường đẫn hiện tại `${PWD}`. vd: `docker run --rm -it -v ${PWD}:/usr/src/project gcc:4.9`
+ Linux đường đẫn hiện tại `$(pwd)`. vd: `docker run --rm -it -v $(pwd):/usr/src/project gcc:4.9`

## Truy cập vào container và exce lệnh
```
docker exec -it <container-name> <cmd>
ex: docker exec -it ubuntu-test /bin/bash or docker exec -it ubuntu-test npm start
ex 2: docker exec -u root -it jenkins bash  -- truy cập bash vs user root
```
 +  -i, --interactive          Keep STDIN open even if not attached
 +   -t, --tty                  Allocate a pseudo-TTY
 + -u, --user string          Username or UID (format:
                            <name|uid>[:<group|gid>])

* Hoặc sử dụng lệnh để truy cập vào container đang chạy
`docker attach <container-name/id>`
## Thoát khỏi container đang truy cập
+ nhấn ctrl+c then ctrl+d 
## show logs 
+ show logs khi CONTAINER đang chạy với tham số - f show live logs
`docker logs -f <CONTAINER>`
## Xem tất cả các tiến trình đang chạy của các container
+ `docker top <CONTAINER>`