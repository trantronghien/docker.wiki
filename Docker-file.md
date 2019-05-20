## Một command của Dockerfile:
### FROM: 
+ Là base image để chúng ta tiến hành build một image mới. Command này phải được đặt trên cùng của Dockerfile
### MAINTAINER: 
+ Command này là tùy chọn, có thể có hoặc không. Nó chưa thông tin của người tiến hành xây dựng lên images.
### RUN: 
+ Sử dụng khi muốn thực thi một command trong quá trình build image
### COPY:
+ Copy một file từ host machine tới docker image. Có thể sử dụng URL cho tệp tin cần copy, khi đó docker sẽ tiến hành tải tệp tin đó đến thư mục đích.
### ENV: 
+ Định nghĩa các biến môi trường
### CMD: 
+ Sử dụng khi muốn thực thi (execute) một command trong quá trình build một container mới từ docker image
### ENTRYPOINT: 
+ Định nghĩa những command mặc định, cái mà sẽ được chạy khi container running.
### WORKDIR:
+ Định nghĩa directory cho CMD
### USER:
+ Đặt user hoặc UID cho container được tạo bởi image
### VOLUME:
+ Cho phép truy cập / liên kết thư mục giữa các container và máy chủ (host machine)
### ADD:
+ Giống lệnh copy nhưng có thể copy từ url

### example: 
```
# xây dựng image mới từ image centos:latest (CENTOS 7)
FROM centos:latest

# Cập nhật các gói và cài vào đó HTTPD, HTOP, VIM
RUN yum update -y
RUN yum install httpd httpd-tools -y
RUN yum install epel-release -y \
    && yum update -y \
    && yum install htop -y \
    && yum install vim -y

#Thiết lập thư mục hiện tại
WORKDIR /var/www/html
# Copy tất cả các file trong thư mục hiện tại (.)  vào WORKDIR
ADD . /var/www/html

#Thiết lập khi tạo container từ image sẽ mở cổng 80
# ở mạng mà container nối vào
EXPOSE 80

# Khi chạy container tự động chạy ngay httpd
ENTRYPOINT ["/usr/sbin/httpd"]

#chạy terminate
CMD ["-D", "FOREGROUND"]
```

## Build image từ docker file.
+ sử dụng lệnh ```docker build -t <ten_image> .``` với -t là `tag` tên image