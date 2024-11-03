## Một số khái niệm Vagrant
### box
+ là VM image template sử dụng để tạo ra máy ảo. Ví dụ: (my_box_docker.box) là một ubuntu đã cài sẵn docker
  ```
  config.vm.box = "my_box_docker" # Hoặc một bản phân phối Ubuntu khác
  config.vm.box_url = "./docker-box/my_box_docker.box" # Đường dẫn đến file box
 ```

### Provisioning
+ Tự động hóa việc cài đặt phần mềm và cấu hình máy ảo sau khi nó được tạo ra. Vagrant hỗ trợ nhiều phương pháp provisioning như Shell scripts, Ansible, Puppet, và Chef.
+ Có thể dùng lệnh `vagrant provision` để app dụng những điều chỉnh `config.vm.provision` cho máy ảo đang chạy
### Synced Folders
+ Tính năng cho phép chia sẻ thư mục giữa máy chủ và máy ảo, giúp dễ dàng phát triển và thử nghiệm mã nguồn. Ví dụ
  ```
  config.vm.box = "my_box_docker" # Hoặc một bản phân phối Ubuntu khác
  config.vm.box_url = "./docker-box/my_box_docker.box" # Đường dẫn đến file box
 ```
  config.vm.define "manager1" do |manager|
        manager.vm.synced_folder "./synced_folder", "/vagrant/synced_folder"   # chia sẽ máy host với máy ảo
    end
 ```

## Một số lệnh Vagrant 
```
vagrant up -- ko có param [machine_name] thì hiểu apply hết tất cả
vagrant up [machine_name]  -- chạy máy ảo dựa trên cấu hình trong Vagrantfile
vagrant ssh [machine_name]  -- Kết nối SSH vào máy ảo
vagrant provision [machine_name] -- Chạy lại các script cấu hình (provisioning) mà không cần khởi động lại máy ảo.
vagrant global-status -- Liệt kê trạng thái của tất cả các máy ảo Vagrant trên hệ thống. Bao gồm name và id 
vagrant status  -- Hiển thị trạng thái của máy ảo trong thư mục chứa Vagrantfile hiện tại.
vagrant reload [machine_name]-- Khởi động lại máy ảo và áp dụng các thay đổi trong Vagrantfile
vagrant destroy -f [machine_name] -- Xóa hoàn toàn máy ảo và các tài nguyên liên quan

# lệnh export 1 máy ảo ra 1 vagrant box để chạy các máy ảo trên box này không cần phải cài lại các phần mềm từ đâu khi máy ảo mới được tạo
vagrant package --base [machine_name] --output my-docker-box.box
vagrant box list -- Liệt kê các box đang được cài đặt
```