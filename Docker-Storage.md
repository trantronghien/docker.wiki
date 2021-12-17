# Docker Storage là gì?
+ trình quản quản lí data của container khi sử dụng Docker.
# Có những loại Storage nào? 
## Có 3 kiểu mount của Docker Storage
+ Volumes: Mount-point sẽ nằm **ở /var/lib/docker/volumes/ của Docker Host **và được quản lý bằng Docker.
+ Bind mounts: Mount-point có thể nằm **ở bất kỳ đâu Docker Host** không được quản lý bởi Docker.
+ Tmpfs mounts: Data sẽ được **lưu vào memory của Docker Host** và sẽ mất đi khi khởi động lại hoặc stop container.

### Volumes
#### Sử dụng Volume khi nào ?
+ Khi chia sẻ dữ liệu giữa nhiều container đang chạy.
+ Lưu dữ liệu tới một server remote hoặc cloud.
+ Khi cần backup, restore hoặc migrate dữ liệu từ Docker Host này sang Docker Host khác.
+ Cần quản lý dễ dàng và thuận tiện hơn so với bind mounts.

### Sử dụng lệnh (Thêm, xóa, hiện thị...)

```
# tạo volume
docker volume create <vol_name>

# Chạy container với volume
docker run -itd -v my-volume:/opt/mount_point/ centos
Hoặc 
docker run -itd --mount type=volume,src=my-volume,dst=/opt/mount_point/ centos
Hoặc
docker run -itd --mount type=volume,source=my-volume,target=/opt/mount_point/ centos

# remove all volume  
docker volume prune or docker volume rm $(docker volume ls -q)

# xem tất cả 
docker volume ps

# thông tin volume container
docker volume inspect <vol_name>

# xóa volume
docker volume rm <option> <vol_name>

# Xóa tất cả: docker volume rm $(docker volume ls -q)
```

### Bind mounts
#### Sử dụng tmpfs mounts khi nào ?
+ Khi chia sẻ file cấu hình từ docker host với container.
+ Chia sẻ thư mục source code hoặc môt trường từ docker host với container
+ Khi cấu trúc filesystem của docker host là rõ ràng và phù hợp với các yêu cầu của bind mount

### Sử dụng lệnh
```
# Sử dụng flag -v Khi sử dụng nếu source folder trên docker host chưa tồn tại, Docker sẽ tự động tạo mới folder
docker run -itd --name my_contanier -v /opt/docker_host_folder/:/opt/ centos

# Sử dụng flag –mount Khi sử dụng flag –mount, thì đảm bảo folder trên docker host đã được tồn tại, nếu không sẽ bị lỗi
mkdir -p /opt/docker_host_folder
docker run -itd --name my_contanier --mount type=bind,src=/opt/docker_host_folder,dst=/opt/ centos

```

### Tmpfs mounts
#### Sử dụng tmpfs mounts khi nào ?
+ Khi bạn không muốn giữ data trên docker host hoặc trong container.
+ Khi muốn bảo mật, hoặc muốn đảm bảo hiệu suất container khi ứng dụng cần ghi một số lượng lớn dữ liệu không liên tục.
+ tmpfs mount sẽ lưu dữ liệu tạm thời trên memory. Khi container stop, tmpfs mount sẽ bị xóa bỏ.

### Sử dụng lệnh
+ Tạo: `docker run -itd --name tmp_mount --mount type=tmpfs,dst=/opt/ centos`