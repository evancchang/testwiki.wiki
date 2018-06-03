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