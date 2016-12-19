#Docker 版本ss-panel使用说明

##Docker版本地址

https://hub.docker.com/r/maxidea/ss-panel/

本Docker镜像基于官方ubuntu版本，已包含所需的nginx、php、mysql、redis、shadowsocks等安装包和环境。

##Docker版本安装

###系统要求

1) Docker要求64位的系统且内核版本至少为3.10（如果是Ubuntu 12.04 LTS，则要求内核版本至少是3.13）

2) 磁盘剩余空间2GB以上

###安装流程

**1) 安装docker**

```wget -qO- https://get.docker.com/ | sh```

**2) 下载镜像**

```docker pull uncledrewgo/ss-panel-separate```

**3) 初次运行镜像（如果已经运行过镜像，管理员以创建，直接进行第6步）**

注意：需要提前运行mysql的[docker image](https://hub.docker.com/r/uncledrewgo/ss-mysql-separate/)

```docker run -d -P --name ss-panel --link ss-mysql:dockerMysql uncledrewgo/ss-panel-separate```

看容器是否正常启动，例如：
```docker ps ```

```CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                                                                                       NAMES
90d665f94787        uncledrewgo/ss-panel-separate    "/usr/bin/supervisord"   13 seconds ago      Up 12 seconds       0.0.0.0:32777->80/tcp, 0.0.0.0:32776->1025/tcp, 0.0.0.0:32775->1026/tcp, 0.0.0.0:32774->1027/tcp, 0.0.0.0:32773->1028/tcp   ss-panel```

进入容器, CONTAINER ID样例里为90d665f94787

```docker exec -i -t < CONTAINER ID > /bin/bash ```

创建ss-panel管理员帐户

```root@[CONTAINER ID]:/ cd /opt/ss-panel; php xcat createAdmin ```

正常输出：

```add admin/ 创建管理员帐号.....Enter your email/输入管理员邮箱: 123@qq.com
Enter password for: 123@qq.com / 为 123@qq.com 添加密码 123
Email: 123@qq.com, Password: 123! Press [Y] to create admin..... 按下[Y]确认来确认创建管理员账户..... Y```

重启动shadowsocks服务：

```root@[CONTAINER ID]:/ supervisorctl restart shadowsocks ```

```root@[CONTAINER ID]:/ supervisorctl restart nginx```

```root@[CONTAINER ID]:/ exit #退出容器```

**4) 保存修改到镜像**

docker commit <container_id> ss-panel

**5)停止并删除正在运行的sspanel容器**

```sudo docker stop < old container id >```

```sudo docker rm < old container id>```

```sudo docker rm < old container id>```

```sudo docker tag < image id > uncledrewgo/ss-panel-separate```

**6) 再次启动镜像，后台运行，并指定端口对外**

（用户端口1025为刚建立的admin账号使用，对应的密码登录ss-panel可见） （1026以后的端口为新用户使用，每创建一个新用户请加一个端口映射，例子如下：TODO测试可以开发300个端口，可能和iptables有关）

```sudo docker run -d -p 80:80 -p 1025:1025 -p 1026:1026 -p 1027-1227:1027-1227 --name ss-panel --link ss-mysql:dockerMysql uncledrewgo/ss-panel-separate```
注意 --link ss-mysql:dockerMysql 是指定docker 版本的mysql 。也可以不适用docker 版本的images

**7）查看sspanle连接mysql container 是否成功**

```docker inspect -f "{{ .HostConfig.Links }}" ss-panel```

###管理ss-panel

1) 用户管理 使用admin账号登录后台：http://youripaddress:port/admin

2) 监控shadowsocks进程

宿主：

```docker exec <CONTAINER ID> supervisorctl tail -f shadowsocks stderr```

或者在容器内：

```supervisorctl tail -f shadowsocks stderr```

