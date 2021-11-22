## Ghi chú ý nghĩa từ khóa config .yaml docker-compose
+ version: version sử dung docker-compose để build
+ services: là object yaml định nghĩa các service container
+ image: tên image để run container
+ environment: mảng các biến môi trường của cần thiết để run container

+ build: khởi tạo services bằng Dockerfile. Mặc định khi khởi tạo container sẽ khởi tạo từ Dockerfile có path được config ở `context`. Trường hợp trong thư mục đó có nhiều Dockerfile và bạn muốn chỉ định cụ thể sẽ khởi chạy từ Dockerfile nào thì bạn cần bổ sung thêm key `dockerfile`

```
 build:
  context: docker/nginx
  dockerfile: Dockerfile
# hoặc context: . định danh thư mục hiện hành
 build:
  context: . 
  dockerfile: docker/nginx/Dockerfile
```

+ restart
```
restart: "no" --> defaut nó sẽ không khởi động lại container trong bâts cứ trường hợp nào
restart: always --> Luôn khởi động lại khi xảy ra lỗi hoặc bị stop
restart: on-failure --> Khởi động lại nếu xả ra lỗi
restart: unless-stopped --> Luôn khởi động lại container khi bị lỗi, ngoại trừ container bị stop
```
+ depends_on: <ten_service> -> (sắp xếp thứ tự chạy) có ý nghĩa service khai báo lệnh này thì nó chờ service khai báo trong depends_on chạy trước và sau đó nó mới chạy
+ network: 

+ ports: maping port của container với port của máy local
```
ports:
 - 3000:3000
 - 4000:3000
``` 

+ volumes: là option nên config, volumes cho phép mount data từ container ra máy local. Khi config option này thì mỗi lần stop container data của container đó sẽ không bị mất đi. (container có 1 đặc điểm là khi bạn stop thì những data sinh ra ở lần chạy trước sẽ bị mất đi)

+ env_file: Chỉ định file lưu trữ các biến môi trường cho container hoặc nếu không sử dụng env_file thì bạn có thể config trực tiếp từng biến môi trường vào container với key environment.
```
env_file:
  - .env
```

+ command: Giống như Dockerfile, khai báo command nào sẽ chạy khi container được chạy

+ example: [link](https://github.com/trantronghien/docker/tree/master/compose)
## build docker compose
`docker-compose build`
## Tạo và chạy các thành phần định nghĩa trong docker-compose.yml
+ run docker-compose mặc định `docker-compose up`
#### example: `docker-compose -f docker-compose.dev.yaml  --env-file ./discover/.env.dev -p discover_system up -d`
+ -f: đường dẫn đến file docker compose
+ --env-file: đường dẫn chỉ định đến file `.env`
+ -p: định nghĩa tên project khi run của docker-compose, nếu không có tham số này docker sẽ lấy tên của folder chứa docker-compose yaml
+ -d: để run background

## Dừng và xóa: image, container, mạng, đĩa tạo ra bởi docker-compose up
`docker-compose down`

## docker compose remove các container
`docker-compose rm -f`
+ -f: force rm khi các container đang chạy

## docker compose stop các container
`docker-compose stop`

## docker compose start các container
`docker-compose start`

## Xem tất cả các tiến trình đang chạy của các container runing 
+ `docker-compose top` hoặc xem của 1 container cụ thể `docker-compose top <service_name>`