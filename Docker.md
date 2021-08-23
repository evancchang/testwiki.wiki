Check current local docker images   
[[images/docker_images.png]]

Run the images with terminal   
[[images/docker_run_terminal.png]]

Check current running docker images   
[[images/docker_ps.png]]

Enter the container   
`$ docker attach [container ID]`   
[[images/docker_attach.png]]

Remove the current container   
`$ docker rm [container ID]`

Remove current local docker images   
`$ docker rmi [IMAGE ID]`

Modify the current images   
`$ docker commit -m "[comments]" [container ID] [repository name]`   
[[images/docker_commit.png]]

Copy host file to the container   
`$ docker cp [host file] [container ID]:[destination]`   
[[images/docker_cp.png]]

Copy file from container to host   
`$docker cp <containerId>:/file/path/within/container /host/path/target`

Note:   
If can't download the docker images, we need to use `docker login` and use the username(use ID, not email address) to login.


### Reference

[Official Docker CLI document](https://docs.docker.com/engine/reference/commandline/cli/)

[Docker從入門到實踐](https://philipzheng.gitbooks.io/docker_practice/content/)


https://docs.docker.com/engine/reference/commandline/run/

https://yingclin.github.io/2018/docker-basic.html

### 使用 容器(Container)
docker 程序是否存在，功能是否正常
`docker info`

### 新建並啟動
```
docker run hello-world  
docker run ubuntu /bin/echo 'Hello world'
```
### 啟動一個 bash 終端，允許使用者進行互動
`docker run -i -t ubuntu /bin/bash`
* -t 選項讓 Docker 分配一個虛擬終端（pseudo-tty）並綁定到容器的標準輸入上。
* -i 則讓容器的標準輸入保持打開。

### 查看系統中的容器列表
`docker ps -a`
只看執行中的
`docker ps`

### 指定容器名稱
有名稱方便重覆使用
`docker run --name my_ubuntu -it -v $PWD/website:/var/www/html/website ubuntu /bin/bash`
* PS C:\docker> docker run --name my_centos -it -v C:/share_folder/:/mnt/test centos:centos7 /bin/bash
* –name <指定名稱> : 可用字元 [a-zA-Z0-9_.-]。
* -v：掛載本地的目錄到容器中的目錄 - 重要的能力。在 Docker Toolbox 中只有 Users 目錄有權限。


Port mapping: local 8080 map to container 80
docker run -p 8080:80 evanctw/webtest


### 啟動已終止容器
`docker start my_ubuntu`
用 ID 也可以
`docker start ac3f3b5f0f4e`

### 進入已啟動的容器
重新啟動後，要 再進入 才能進行操作
`docker attach my_ubuntu`
* attach 會接到啟動時指定的 /bin/bash 實例。所以多個視窗同時 attach 到同一個容器的時候，所有視窗都會同步顯示。
* 從 stdin 中 exit， 會導致容器停止。
`docker exec -i -t my_ubuntu /bin/bash`
* 如果啟動時沒有下 /bin/bash，就要用 exec 去建立 bash 的實例。
從 stdin 中 exit， 不會導致容器停止。