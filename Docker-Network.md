# Network Driver
+  Docker Network Drivers cung cấp implement giúp cho network hoạt động, nó đc chia thành 2 loại 

## Một số tình huống:
+ Mong muốn chạy 1 container A để các container khác mạng có thể kết nối được. Giải pháp là cho container A **join mạng bridge mặc định của docker** sau đó truy cập qua địa chỉ **Gateway IP bridge** mặc định của docker `host.docker.internal` và linux(`172.17.0.1`)

```
- Cách 1: chạy lệnh docker run với không có tham số network mặc định sẽ được add vào mạng bridge 
- Cách 2: trên docker compose thêm tham số `network_mode: bridge` 
Sau khi chạy container B có thể truy cập container A bằng địa chỉ http://host.docker.internal:port_public_host, với linux là http://172.17.0.1:port_public_host
```
+ Mong muốn chỉ máy host và docker có thể truy cập với các port đã maping. Giải pháp là sử dụng địa chỉ **Loopback interface** để maping port

```
127.0.0.1:8080:80           --> địa chỉ loopback interface local chỉ máy local truy cập nội bộ
0.0.0.0:8080:80 = 8080:80   --> mọi IP trong mạng đều có thể truy cập được
192.168.1.10:8080:80  -->   mọi IP trong mạng cùng với card mạng có địa chỉ ip mới có thể truy cập
```

##  Native Drivers: 
+ là phần native của Docker Engine và được cung cấp bởi Docker.
![](https://github.com/trantronghien/docker/blob/master/src/1_FfJVcH3h1h9vyh0dzUxHWQ.png?raw=true)

### Default network (bridge, host, none)
![](https://github.com/trantronghien/docker/blob/master/network/docker-network-default.png)
### Overlay network có 2 dạng (sử dụng docker swarm)
#### Ingress Network: được tạo theo mặc định khi khởi tạo 1 docker swarm
+ one host: phù hợp và giải quyết vấn đề có nhiều container mapping chung port giống nhau
***
 ![](https://github.com/trantronghien/docker/blob/master/network/Ingress_Network_one_Node.gif)
+ multi host: Phù hợp và giải quyết vấn đề giao tiếp giữa các container ở nhiều host, cluster khác nhau
***
 ![](https://github.com/trantronghien/docker/blob/master/network/docker_ingress_network_multi_node.gif)

#### Custom Overlay network: tạo và tùy chỉnh theo yêu cầu mong muốn

## Remote Drivers:
+ được tạo bởi cộng đồng và các nhà cung cấp khác. Drivers này có thể được sử dụng để cung cấp tích hợp với phần mềm và phần cứng đương nhiệm. Người dùng cũng có thể tạo drivers riêng trong trường hợp họ muốn chức năng cụ thể mà drivers hiện tại không hỗ trợ.

## Một số cmd với network

### Kiểm tra show tất cả danh sách network 
+ `docker network ls`
+ kết quả: NETWORK ID     |     NAME         |       DRIVER       |       SCOPE
### Kiểm tra danh sách các container đang trong network nào
+ `docker network inspect <NAME_NETWORK>`

### Để join container này vào 1 network cụ thể
+ mặc định nếu không chỉ định cụ thể network khi run 1 CONTAINER nào đó thì nó sẽ được join vào mạng bridge mặc định của docker 
+ `docker network connect <NAME_NETWORK> <NAME_CONTAINER>`
+ vd: 
* trước khi join ![](https://github.com/trantronghien/docker/blob/master/src/docker-network-1.png?raw=true)
+ chay `docker run -it --name B3 --network myNetwork busybox` va `docker run -it --name B4 --network myNetwork busybox`
+ chạy lệnh `docker network connect birdge B3` để join B3 vào mạng bridge 
* sau khi join ![](https://github.com/trantronghien/docker/blob/master/src/network-docker-2.png?raw=true)

### tạo ra 1 network 
+ `docker network create --driver <DRIVER_TYPE> <NAME_NETWORK>`

### xóa 1 network
 + `docker network rm <NAME_NETWORK>`

## Docker DNS server
+ Cách docker DNS làm việc là nó lưu thông tin gồm hostname ứng với ip cấp phát cho container đó vào 1 bảng và hostname là tên của container. 
![](https://github.com/trantronghien/docker/blob/master/network/docker_DNS_.gif)
+ Nó sẽ giải quyết vấn đề khi restart lại các container thì ip của các container sẽ đc cấp phát lại gây lỗi cho các container khác khi dùng địa chỉ ip để connect và giao tiếp với nhau.
![](https://github.com/trantronghien/docker/blob/master/network/connect_by_name_container.png)