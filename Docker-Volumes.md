### remove all volume  
`docker volume prune` or `docker volume rm $(docker volume ls -q)`

### xem tất cả 
`docker volume ps `
### thông tin volume container
`docker volume inspect <vol_name>` 
### tạo volume
`docker volume create <vol_name>`
### xóa volume
`docker volume rm <option> <vol_name>`