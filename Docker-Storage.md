# Docker Storage là gì?
+ trình quản quản lí data của container khi sử dụng Docker.
# Có những loại Storage nào? 
## Có 3 kiểu mount của Docker Storage
+ Volumes: Mount-point sẽ nằm **ở /var/lib/docker/volumes/ của Docker Host **và được quản lý bằng Docker.
+ Bind mounts: Mount-point có thể nằm **ở bất kỳ đâu Docker Host** không được quản lý bởi Docker.
+ Tmpfs mounts: Data sẽ được **lưu vào memory của Docker Host** và sẽ mất đi khi khởi động lại hoặc stop container.

## Volumes
+ Được Docker quản lý, lưu trữ lâu dài
+ Chia sẻ dữ liệu lâu dài giữa container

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

# docker composer
volumes:
 app_data:
    driver: local
    driver_opts: 
      type: none #  Chỉ định kiểu mount
      device: /home/user/app_data  # Đường dẫn trên máy host, dữ liệu volume app_data sẽ được lưu ở đg dẫn này
      o: bind # loại mount được áp dụng như bind, nfs, cifs
```

## Volume trong Docker swarm
+ trong docker swarm các task(container) trong các node(machine) khác nhau **không thể truy cập cùng một volume**. Giải pháp sử dụng volume loại **networked storage** hoặc **volume driver** hỗ trợ chia sẻ dữ liệu trên các node khác nhau.

### Một số loại networked storage
+ NFS (Network File System)
+ SMB (Server Message Block)
+ GlusterFS
+ Portworx
+ Rex-Ray


***

## Bind mounts
+ Gắn kết thư mục cụ thể từ máy host, do OS quản lý
+ Chia sẻ dữ liệu phát triển với host

### Sử dụng lệnh
```
# Sử dụng flag -v Khi sử dụng nếu source folder trên docker host chưa tồn tại, Docker sẽ tự động tạo mới folder
docker run -itd --name my_contanier -v /opt/docker_host_folder/:/opt/ centos

# Sử dụng flag –mount Khi sử dụng flag –mount, thì đảm bảo folder trên docker host đã được tồn tại, nếu không sẽ bị lỗi
mkdir -p /opt/docker_host_folder
docker run -itd --name my_contanier --mount type=bind,src=/opt/docker_host_folder,dst=/opt/ centos

```

***

## Tmpfs mounts
+ Lưu trữ trong RAM, dữ liệu mất khi container dừng
+ Khi bạn không muốn giữ data trên docker host hoặc trong container.
+ Khi muốn bảo mật, hoặc muốn đảm bảo hiệu suất container khi ứng dụng cần ghi một số lượng lớn dữ liệu không liên tục.

### Sử dụng lệnh
+ Tạo: `docker run -itd --name tmp_mount --mount type=tmpfs,dst=/opt/ centos`