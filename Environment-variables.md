# EVN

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