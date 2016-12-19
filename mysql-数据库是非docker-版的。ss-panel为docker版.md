----
###一、基础环境安装和配置
#####安装docker
```sudo yum -y install docker```
#####启动docker服务
```sudo systemctl start docker```
#####开启开机启动
```sudo systemctl enable docker```
#####运行一个container
```sudo docker run hello-world ```
发现有报错~~~
![io/timeOut](http://upload-images.jianshu.io/upload_images/1860190-aba5030707d484fe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
没关系，只要重启docker服务即可
```sudo systemctl restart docker ```

成功！！！，下面进行vpnServer的搭建

-----
###二、数据库的配置
正常安装mysql后：[安装教程](http://www.jianshu.com/writer#/notebooks/6792902/notes/7655533)

创建数据库：
```
create database my_dababase_name;
```
创建ss-panel用户和授权
```
CREATE USER 'ss-user'@'%' IDENTIFIED BY 'ss-passwd';
GRANT all ON my_dababase_name.* TO 'ss-user'@'%';
```
初始化数据库
```
mysql -uss-user -pss-passwd my_dababase_name< ./shadowsocks.sql
mysql -uss-user -pss-passwd my_dababase_name< ./db-160212.sql
```
导入备份的用户数据
```
mysql -uss-user -pss-passwd my_dababase_name< ./backup/sspanel2016121615.sql
```
开放3006端口
```
sudo firewall-cmd --zone=public --add-port=3306/tcp --permanent
sudo firewall-cmd --reload
```
sql文件在这里查找[传送门](https://github.com/UncleDrewGo/ss-panel-separate/tree/master/mysql_script)。

-----
###三、docker版的应用程序配置
#####下载源码
```
git clone https://github.com/UncleDrewGo/ss-panel-separate.git
```
#####修改配置参数
ss-panel 需要修改 .env.example 、 docker/.env 、 docker/Config.py中所有涉及到mysql数据的配置进行修改，包括host ,db_name, db_user, db_passwd。其他根据说明进行修改
#####修改工具脚本中的数据库信息，包括路径等
[项目入口](https://github.com/UncleDrewGo/ss-panel-separate)中的**mysql_script**目录中，进行相关脚本的配置
#####docker 制作镜像
完成相关数据库和脚本的配置后，cd到 Dockerfile 所在位置
```
docker build ./ 生成一个没有标签的镜像
sudo docker tag <imageID> uncledrewgo/my-sspanel 打标签
```
#####初次运行docker（如果以进行过此步骤，则忽略。此步骤主要为了创建超级管理员，给数据库中增加一条初始数据）
```
docker run -d -P --name my-sspanel  uncledrewgo/my-sspanel 
```
进入容器
```
docker exec -i -t < CONTAINER ID > /bin/bash

```
创建ss-panel管理员帐户
```
root@[CONTAINER ID]:/ cd /opt/ss-panel; php xcat createAdmin
```

正常输出：
>add admin/ 创建管理员帐号.....Enter your email/输入管理员邮箱: 123@qq.com Enter password for: 123@qq.com / 为 123@qq.com 添加密码 123 Email: 123@qq.com, Password: 123! Press [Y] to create admin..... 按下[Y]确认来确认创建管理员账户..... Y

重启动shadowsocks服务：
```
root@[CONTAINER ID]:/ supervisorctl restart shadowsocks

root@[CONTAINER ID]:/ supervisorctl restart nginx

root@[CONTAINER ID]:/ exit #退出容器
```
保存修改到镜像
```
docker commit my-sspanel 
```
停止并删除正在运行的sspanel容器
```
sudo docker stop < old container id >

sudo docker rm < old container id>

sudo docker rmi < old image id>

sudo docker tag < image id > uncledrewgo/my-sspanel 
```

#####再次运行docker
```
sudo docker run -d -p 80:80  -p 1025-1227:1025-1227 --name my-sspanel uncledrewgo/my-sspanel
```
注意启动docker 可能报错原因
- 端口开启的太多了，解决方案：减少端口的个数
- >failed to create endpoint ss-mysql on network bridge: iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0 --dport 3306 -j DNAT --to-destination 172.17.0.2:3306 ! -i docker0: iptables: No chain/target/match by that name.解决方案，重启docker 服务
systemctl restart docker

---
###四、客户端配置
各客户端下载地址！
1.[官网下载1](https://shadowsocks.com/client.html), [官网下载2](https://shadowsocks.org/en/download/clients.html),[其他](https://busi.me/archives/32/)

---
###五、程序源码
[github原版](https://github.com/maxidea-com/ss-panel)
[github docker版：数据库分离](https://github.com/UncleDrewGo/ss-mysql-separate)
[github docker版：应用程序分离](https://github.com/UncleDrewGo/ss-panel-separate)

---
###六、DockerFile解读
> # ss-panel
***首先 ```docker build``` 的时候回用到次文件***
***VERSION 3.0***
*** auto build from my github project:https://github.com/maxidea-com/ss-panel***
***依赖基础***
FROM ubuntu:14.04
***make sure the package repository is up to date***
***下载redis相关***
RUN apt-get -y update && apt-get install -y redis-server
***以非交互方式下载配置mysql***
RUN echo "mysql-server-5.6 mysql-server/root_password password pw123456" | sudo debconf-set-selections
RUN echo "mysql-server-5.6 mysql-server/root_password_again password pw123456" | sudo debconf-set-selections
RUN apt-get -y install mysql-server-5.6
***下载相关工具***
RUN apt-get -y install git curl php5 php-guzzle php5-mysql nginx php5-fpm
***下载python安装包管理工具pip,python链接mysql工具cymysql***
RUN apt-get install -y python-pip python-m2crypto
RUN pip install cymysql
***下载shadowsocks分支manyuser***
RUN cd /opt; git clone -b manyuser 
https://github.com/mengskysama/shadowsocks.git
***删除相关配置文件***
RUN rm -f /opt/shadowsocks/shadowsocks/Config.py
RUN rm -f /opt/shadowsocks/shadowsocks/config.json
***下载经常管理工具***
RUN apt-get -y install supervisor
***clone ss-panel项目***
RUN cd /opt; git clone https://github.com/maxidea-com/ss-panel.git
***下载安装php依赖管理工具composer***
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/bin --filename=composer
RUN cd /opt/ss-panel/; composer install
RUN chmod -R 777 /opt/ss-panel/storage
***删除nginx默认配置文件***
RUN rm -f /etc/nginx/sites-available/default
***拷贝host下的一些配置文件到image中***
ADD Config.py /opt/shadowsocks/shadowsocks/Config.py
ADD config.json /opt/shadowsocks/shadowsocks/config.json
ADD shadowsocks.conf /etc/supervisor/conf.d/shadowsocks.conf
ADD supervisor.conf /etc/supervisor/conf.d/supervisor.conf
ADD 3line.sh /opt/3line.sh
ADD mysql-init.sh /opt/mysql-init.sh
ADD .env /opt/ss-panel/.env
ADD default /etc/nginx/sites-available/default
***运行初始化脚步***
RUN /bin/bash /opt/3line.sh
RUN service mysql start
RUN /bin/bash /opt/mysql-init.sh
***清理垃圾***
RUN apt-get clean && apt-get autoclean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
***设定暴露端口***
EXPOSE 80 1025 1026 1027 1028
CMD ["/usr/bin/supervisord"]
***作者信息***
MAINTAINER SimonXu, maxidea@gmail.com
