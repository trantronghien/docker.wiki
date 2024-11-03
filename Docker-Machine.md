## Docker Machine
+ Dòng lệnh docker-machine dùng để **quản lý và tạo nhiều máy ảo** trên máy host local.

## Cài đặt 
+ Linux và MacOS: đọc tại https://github.com/docker/machine/releases
+ windows: tải file exe từ `https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-Windows-x86_64.exe` sau đó đổi tên thành `docker-machine.exe` và cài đặt biến môi trường để sử dụng cmd với Docker Machine.

## Tạo Docker Machine
+ Lưu ý ở windows có máy ảo hyperv nên có thể dùng `hyperv `làm driver khi tạo Docker Machine

```
# Máy host Mac, Linux, Windows dùng VirtualBox
docker-machine create --driver virtualbox <name-machine>

# Nếu máy Windows chạy Hyper V
docker-machine create --driver hyperv <name-machine>
# chỉ định switch network có thể vào hyper manager để tạo và kiểm tra
docker-machine create --driver hyperv --hyperv-virtual-switch <name_switch> [Machine Name]
vd: docker-machine create --driver hyperv --hyperv-virtual-switch "Default Switch" V1
```
+ Tạo cluster swarm với docker-machine script powershell:  [link](https://github.com/ericcollazo/hyperv-cluster)

## Một số dòng lệnh cơ bản
```
## Liệt kê các máy Docker Machine trong hệ thống
docker-machine ls

# Chạy một Docker Machine đang dừng
docker-machine start name-machine

# Dừng một Docker Machine đang chạy
docker-machine stop name-machine

# Xóa một Docker Machine
docker-machine rm name-machine

# Lấy thông tin địa chỉ IP của 1 Docker Machine đang chạy
docker-machine ip name-machine

# Copy dữ liệu từ máy Host vào một máy Docker Machine đang chạy
docker-machine scp filesource name-machine:/path-docke-machine/
docker-machine scp -r directory name-machine:/path-docke-machine/

# VÀO TERMINAL CỦA DOCKER MACHINE
docker-machine ssh name-machine
    
```

# Vagrant
+ giải pháp thay thế cho docker machine. vì Vagrant tạo ra các máy ảo dễ dàng thông qua một tập tin cấu hình đơn giản gọi là `Vagrantfile`. [link](https://github.com/trantronghien/docker/wiki/T%E1%BA%A1o-Machine-%E1%BA%A3o-b%E1%BA%B1ng-Vagrant)
 