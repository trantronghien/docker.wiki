## Để Build một image từ Dockerfile:
+ sử dụng lệnh ```docker build -t <ten_image> .``` với -t là `tag` tên image

## Một số tricks giúp keep Running khi run 1 Container
+ khi image chúng ta build đã start 1 service mặc định nào đó giúp container luôn running ví dụ như `ENTRYPOINT [ "httpd" ]` thì không cần những tricks dưới
+ cách 1: sử dụng lệnh tail: `ENTRYPOINT ["tail", "-f", "/dev/null"]`
+ cách 2; hoặc dùng lệnh ping: `CMD ping localhost` ...

## Một số command của Dockerfile:
### FROM: 
+ Là base image để chúng ta tiến hành build một image mới. Command này phải được đặt trên cùng của Dockerfile
+ ex: `FROM ubuntu`

### MAINTAINER: 
+ Command này là tùy chọn, có thể có hoặc không. Nó chưa thông tin của người tiến hành xây dựng lên images. 
+ ex: `MAINTAINER trantronghien@gmail.com`
### RUN:
+ Sử dụng khi muốn thực thi một command trong quá trình build image
+ ex: 
```
RUN apt-get update
RUN apt-get install curl -y
```
+ Gộp các chỉ dẫn lệnh RUN để có thể giảm kích thước của Docker Image:
```
# cách kém hiệu quả vì vì khi build sẽ sinh ra 3 layer riêng biệt được tạo do có 3 chỉ dẫn lệnh RUN được chạy 
  RUN wget -O myfile.tar.gz http://example.com/myfile.tar.gz
  RUN tar -xvf myfile.tar.gz -C /usr/src/myapp
  RUN rm myfile.tar.gz

# khắc phục bằng cách gộp thành 1 lênh RUN duy nhất
 RUN wget -O myfile.tar.gz http://example.com/myfile.tar.gz \
  && tar -xvf myfile.tar.gz -C /usr/src/myapp \
  && rm myfile.tar.gz

# Ví dụ install nhiều package
RUN apt-get update && apt-get install -y \
  ping \
  nano \
  git \

```

### CMD: 
+ Sử dụng khi muốn thực thi (execute) một command trong quá trình start một container
+ ex: `CMD ["curl", "ipinfo.io"]` or `CMD echo "Xin chào các bạn"`

### ENTRYPOINT: 
+ Định nghĩa những command mặc định, giống như CMD lệnh sẽ được thực thi khi container running. Thường dùng để start các process hoặc service cần thiết khi run container. 

==> khác nhau giữa CMD và ENTRYPOINT: Sự khác biệt của ENTRYPOINT và CMD là lệnh ENTRYPOINT và các tham số không bị ignore khi Docker container chạy. Còn CMD thì ngược lại


### COPY:
+ Copy một file từ host machine tới docker image. Có thể sử dụng URL cho tệp tin cần copy, khi đó docker sẽ tiến hành tải tệp tin đó đến thư mục đích.
cú pháp: `COPY <src>... <dest> hoặc COPY ["<src>",... "<dest>"]`
++ src: có thể khai báo nhiều file, thư mục, có thể sử dụng các ký hiệu như *,?,...
++ dest: phải là đường dẫn tuyệt đối hoặc có quan hệ với chỉ thị WORKDIR
+ ex: `COPY ./ /var/www/html`
### ADD:
+ Giống lệnh copy nhưng có thể copy từ url
ex:
```
ADD http://example.com/big.tar.xz /usr/src/things/
RUN tar -xJf /usr/src/things/big.tar.xz -C /usr/src/things
RUN make -C /usr/src/things all
```

+ **Một lưu ý quan trọng** với ADD và COPY là `COPY/ADD <src>:<dest>` với path của <src> phải là nằm trong Dockerfile trở đi không được sử dụng như `../../something/ /something` src không hợp lệ mặc định docker sẽ lấy coi <src> đường dẫn hiện hành của Dockerfile

### ENV:
+ Định nghĩa các biến môi trường
+ cu pháp: `ENV <key> <value>`

### WORKDIR:
+ Định nghĩa directory cho CMD, tức là khi truy cập vào container thì thư mục hiện hành chính là thư mục trong đường dẫn ta đã định nghĩa ở WORKDIR
+ ex: `WORKDIR /path/to/workdir` 

### USER:
+ Đặt user hoặc UID cho container được tạo bởi image
+ ex: `USER daemon`
+ Set username hoặc UID để chạy các lệnh RUN, CMD, ENTRYPOINT trong dockerfiles.

### VOLUME:
+ Cho phép truy cập / liên kết thư mục giữa các container và máy chủ (host machine)
+ ex: `VOLUME ["/data"]`
+ mount thư mục từ máy host và container. Tương tự option -v khi tạo container.
+ Thư mục chưa volumes là /var/lib/docker/volumes/. Ứng với mỗi container sẽ có các thư mục con nằm trong thư mục này. Tìm thư mục chưa Volumes của container sad_euclid:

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