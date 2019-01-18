## Build Image 
```
docker build .
```
## run Image 
```
docker run --name <name container> <image name>

ex: docker run --rm -d -p 3000:3000 docker-express:latest
-p: port
-rm: remove
-d: chạy background
```

