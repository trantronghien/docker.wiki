## Copy file Từ docker container qua local
```
docker cp <container-name>:/<file-name> <patch local copy> 
ex:
docker cp ubuntu-test:/hien.txt C:
```
## Copy file Từ Local -> docker container
```
docker cp <patch local copy> <container-name>:/<file-name>

ex: docker cp ./anlys.txt ubuntu-test:/
```