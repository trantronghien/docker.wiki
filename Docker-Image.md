## Build Image 
```
docker build -f <file-name docker file> -t <image--name> .
ex: docker build -f dockerfiles/Dockerfile.debug -t myapp_debug .
```
## run Image 
```
docker run --name <name container> <image name>

ex: docker run --rm -d -p 3000:3000 docker-express:latest
-p: port
-rm: remove
-d: chạy background
```

