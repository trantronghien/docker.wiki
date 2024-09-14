# Docker Swarm
+ Docker Swarm orchestrator   
+ là một công cụ quản lý cluster container(orchestrator) của docker
+ các khái niệm:
  + Cluster: một tập hợp các node (máy chủ) tham gia vào cùng một cluster
  + Node: một máy chủ hoặc máy ảo tham gia vào cluster
  + Service: một dịch vụ được triển khai trên cluster, có thể có nhiều task (container)
  + Task: một instance của service được chạy trên một node
  + docker stack là một command giúp quản lý cluster của containter thông qua docker swarm. thường được mô tả trong `docker-compose.yml`. lệnh deploy `docker stack deploy docker-compose.yml`

## Thực hành docker swarm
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

# join vào swarm cluster: 
docker swarm join-token manager -> để hiện thị token join vào swarm cluter vs vai trò là manager
docker swarm join-token worker -> lấy token join vs vai trò worker
docker swarm join <token>

# tạo service với 3 task(container)
docker service create --name my_service --replicas 3 nginx
docker service update  --replicas 5  my_service   --- update thông số cho cluster
docker service ps <service_name>
```