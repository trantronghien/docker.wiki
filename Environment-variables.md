# EVN
+ Là biến môi trường có sẵn trong container và được lấy và sử dụng trong khi container runing
+ Trick để kiểm tra giá trị của EVN trong container bằng lệnh `echo $TEN_BIEN`.

# Sử dụng trong docker-compose
+ có thể set các biến môi trường ở với từ khóa `environment`
```
 environment:
      PMA_HOST: database
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      PMA_PORT: ${DB_PORT}
      UPLOAD_LIMIT: 2048M
      MEMORY_LIMIT: 2048M
      MAX_EXECUTION_TIME: 300
```
+ Lấy giá trị config trong file docker-compose bằng cách tạo ra file .env **cùng thư mục với docker-compose** mặc định docker sẽ lấy những giá trị trong file .env
+ hoặc dùng env_file: để chỉ định một hoặc nhiều file  _.env cho docker-compose.
```
env_file:
    - a.env
    - b.env
```
+ hoặc chỉ định file env khi chạy docker-compose. vd: `docker-compose --env-file ./docker/env.prod up`.
+ cách lấy giá trị từ file .env với cú pháp `${TEN_BIEN}` hoặc `$TEN_BIEN`

### Lưu ý: 
+ Lỗi không nhận đc các biến ENV khi chỉ định env_file với đường dẫn ko cùng thư mục với với file docker-compose. Dùng dòng lệnh để chỉ định đường dẫn khi chạy sẽ khắc phục đc.
+ Khác nhau giữa environment và env_file? 
+ Không nên nhầm lẫn giữa environment và env_file: env_file chỉ lấy được trong phạm vi docker-compose trong khi đó environment thì set biến cho container
+ Nhưng theo thử nghiệm: thì khi tôi set đường dẫn file .env với env_file trong file docker-compose và cùng lúc chỉ định bằng dòng lệnh khi chạy thì trong container vẫn lấy được tất cả các biến định nghĩa trong .env mặc dù những biến đó không hề đc set trong environment 
```
# chỉ định trong file docker-compose
env_file:
  - ./.env.prod
# run 
docker-compose --env-file ./.env.prod up -d
```

# Sử dụng trong dockerfile
+ Lệnh `ENV <key_name_env>=<value>` vd: `ENV VARIABLE_NAME="some value"`

# Sử dụng trong lệnh run container
```
 docker run -d -t -i 
-e DB_NAME='foo' \
-e DB_USER_NAME='bar' \
-e DB_PASSWORD='hidden' \
...
```

***

# ARG
+ chỉ hoạt động trong quá trình build images

### Sử dụng Trong dockerfile
```
# Tạo biến 
ARG some_variable_name
# hoặc set với 1 giá trị mặc định:
#ARG some_variable_name=default_value

# Sử dụng variable
RUN echo "Oh dang look at that $some_variable_name"
```

### Sử dụng Trong lệnh build images 
+ có thể set ARG với tag `--build-arg`
+ vd: `docker build --build-arg some_variable_name=a_value`

### Sử dụng Trong docker-compose
```
version: '3'

services:
  somename:
    build:
      context: ./app
      dockerfile: Dockerfile
      args:
        some_variable_name: a_value
```