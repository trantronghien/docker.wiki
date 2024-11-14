# Khái niệm
+ Docker Swarm orchestrator   
+ là một công cụ quản lý cluster container(orchestrator) của docker
+ các khái niệm:
  + Cluster: một tập hợp các node (máy chủ) tham gia vào cùng một cluster
  + Node: một máy chủ hoặc máy ảo tham gia vào cluster
  + Service: một dịch vụ được triển khai trên cluster, có thể có nhiều task (container)
  + Task: một instance của service được chạy trên một node
  + docker stack là một command giúp quản lý cluster của containter thông qua docker swarm. thường được mô tả trong `docker-compose.yml`.
lệnh deploy `docker stack deploy docker-compose.yml`

# Thực hành docker swarm
```
# sử dụng docker machine tạo ra 3 máy host
docker-machine create --driver virtualbox  --virtualbox-no-vtx-check manager
docker-machine create --driver virtualbox  --virtualbox-no-vtx-check worker1
docker-machine create --driver virtualbox  --virtualbox-no-vtx-check worker2
# truy cập ssh 
docker-machine ls --> hiện thị ds
docker-machine ssh <ten_machine> --> truy cập ssh vào machine

#xem địa chỉ ip của máy manager
docker-machine ip manager  --> 
khởi tạo docker swarm cho node manager:
docker swarm init
docker swarm init --advertise-addr <MANAGER-IP> --> nếu gặp lỗi vì có 2 interface mạng thì phải khai báo ip của interface mạng muốn dùng

# join vào swarm cluster: (thực hiện việc lấy token trên một máy host)
docker swarm join-token manager -> lấy token join vào swarm cluter vs vai trò là manager
docker swarm join-token worker -> lấy token để các máy khác join với vai trò worker
docker swarm join <token>  --> qua máy khác để chạy join tương ứng với token role cần join vào cluster
docker node ls  --> kiểm tra cluster
# Một số lệnh docker node:
docker node demote <current-manager-node-name>   -- từ bỏ quyền làm node leader trong swarm 
docker node promote <node-name>             -- Nhận quyền làm node leader trong swarm 

# tạo service với 3 task(container)
docker service create --name my_service --replicas 3 nginx
docker service update  --replicas 5  my_service   --- update thông số cho cluster
docker service ps <service_name> -- kiểm tra thông tin container trong services
docker service logs <service-id>  -- kiểm tra logs của các container chạy trong service
docker info  -- lệnh này khả dụng node manager ở xem được địa chỉ ip các node manager ...
```

# Thực hành docker swarm với stack
- docker stack sẽ thay thế những lệnh trên để tạo từng service thì bây giờ đc mô tả vào 1 file và deploy trên mô trường production
- giải thích file docker stack: [swarm-stack.yml](https://github.com/trantronghien/docker/raw/master/docker%20stack/swarm-stack.yml)

```
# giống docker compose nhưng bổ sung một số tag sau:
...
    deploy:  # cấu hình deploy service trên swarm, không hoạt động khi sử dụng docker-compose
      replicas: 1  # số lượng container sẽ chạy trên các node worker
      update_config: # cấu hình update được áp dụng khi cập nhật service
        parallelism: 2 # số lượng container cập nhật cùng lúc
        delay: 10s # thời gian delay giữa các lần cập nhật
      restart_policy: # cấu hình restart khi container theo điều kiện nào
        condition: on-failure # điều kiện restart khi container bị lỗi
...
    deploy:
      placement: # service này sẽ được chạy trên node nào manager
        constraints: [node.role == manager]
    ...
    deploy:
      mode: replicated # chế độ chạy container theo số lượng
      replicas: 1
      labels: [APP=VOTING] # label của service
      restart_policy:
        condition: on-failure
        delay: 10s
        max_attempts: 3
        window: 120s # thời gian cửa sổ để xác định số lần thử lại
      placement:
        constraints: [node.role == manager]
.....

### Thực hành lệnh
# docker stack deploy -c <file_name.yml> <ten_service>, tạo cũng như update servise bằng stack 
docker stack deploy -c swarm-stack.yml voteapp

# xem tất cả các stack đang chạy
docker stack ls
# xem thông tin các container, node, status.. trong stack
docker stack ps voteapp
# xem thông tin service của stack
docker stack services voteapp
# xem DS service đang được chạy
docker service ls
# kiểm tra network 
docker network ls
# edit file và update bằng lệnh
docker stack deploy -c swarm-stack.yml voteapp
# xóa tất cả các service bằng stack
docker stack rm voteapp
```

***

# Một số vấn đề gặp phải 
## Vấn đề 1: Share Image
+ khi chạy docker stack với cấu hình 1 task nào đó được build từ dockerfile thì docker sẽ tự tạo image trên Registry của chính node đó. những node khác không có sẽ bị lỗi. khắc phục
+ Cách 1: là đẩy image đã build lên `Docker Hub` hoặc 1 `Private Registry(hub)`
+ Cách 2: Sử Dụng Local Registry với Docker Swarm
```
# Khởi tạo một dịch vụ registry
docker service create --name registry --publish published=5000,target=5000 --constraint 'node.role == manager' registry:2
Lệnh trên sẽ:
+ Tạo một dịch vụ tên là registry. 
+ với registry:2 là tên image sử dụng với version 2
+ Public cổng 5000, để các node khác trong Swarm có thể truy cập thông qua <manager-ip>:5000.
# Gán tag cho image với địa chỉ của registry cục bộ
docker tag my-node-app:latest <manager-ip>:5000/my-node-app:latest
# Push image lên registry cục bộ
docker push <manager-ip>:5000/my-node-app:latest
# Cấu hình file docker-stack.yml
services:
  app:
    image: <manager-ip>:5000/my-node-app:latest

# Kiểm tra ở các node khác với lệnh pull image từ registry đc dk trên manager 
docker pull <manager-ip>:5000/my-node-app:latest

# thêm cấu hình cho daemon của từ node thêm insecure-registries
/etc/docker/daemon.json
{
        ...
        "insecure-registries": ["<manager-ip>:5000"]
        ...
}
sudo systemctl restart docker   --> start lại docker
```

+ Cách 3: Sử Dụng Lệnh docker save và docker load để Phân Phối Image Thủ Công
```
# B1: Export image từ node build
docker save my-node-app:latest -o my-node-app.tar
# B2: Copy file image (my-node-app.tar) sang các node khác
# B3: Load image vào Docker trên các node khác
docker load -i my-node-app.tar
```

## Vấn đề 2: Share và đồng bộ Dữ liệu giữa các node
+ trong docker swarm các task(container) trong các node(machine) khác nhau **không thể truy cập cùng một volume**. Giải pháp sử dụng volume loại **networked storage** hoặc **volume driver** hỗ trợ chia sẻ dữ liệu trên các node khác nhau.

### Một số loại networked storage
+ NFS (Network File System)
+ SMB (Server Message Block)
+ GlusterFS
+ Portworx
+ Rex-Ray

## Vấn đề 3: Tại sao các container trong Docker Swarm có thể sử dụng cùng một cổng mà không gặp xung đột?
+ Docker Swarm sử dụng cơ chế **Load Balancing, Virtual IP, và Overlay Network** để phân phối lưu lượng đến các task (container) khác nhau, cho phép các task trong cùng một service lắng nghe trên cùng một cổng mà không gây xung đột.
+ Khi chạy docker swarn service trên 3 node khác nhau thì truy cập bằng ip hoặc host của bất kỳ của node nào cũng được vì Docker Swarm tự phân phối nhờ Load Balancing.


***

# Thực hành với Portainer để quản lý với vagrant
[link](https://github.com/trantronghien/docker/tree/master/vagrant)