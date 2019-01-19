## Dockerfile 
```
WORKDIR: Tạo thư mục trong docker container nhảy đến thư mục này khi connect container
ex: WORKDIR /usr/src/app
EXPOSE: cổng mặc định
ex: EXPOSE 8080
VOLUME: 
ex: VOLUME /bin/bash
```
## Build Image 
```
docker build -f <file-name docker file> -t <image--name> .
ex: docker build -f dockerfiles/Dockerfile.debug -t myapp_debug .
```
## Run Image 
```
docker run --name <name container> <image name>

ex: docker run --rm -d -p 3000:3000 docker-express:latest
-p: port
-rm: remove
-d: chạy background
```

