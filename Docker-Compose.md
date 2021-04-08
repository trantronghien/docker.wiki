## build docker compose
`docker-compose build`
## Tạo và chạy các thành phần định nghĩa trong docker-compose.yml
`docker-compose up`

## Dừng và xóa: image, container, mạng, đĩa tạo ra bởi docker-compose up
`docker-compose down`

## docker compose remove các container
`docker-compose rm -f`
+ -f: force rm khi các container đang chạy

## docker compose stop các container
`docker-compose stop`

## docker compose start các container
`docker-compose start`

## kiểm tra list network 
```
docker network ls
```
## kiểm tra list network 
```
docker network inspect <network-name>
```