#树莓派3+docker配置过程

##配置步骤


	1.烧录树莓派镜像
	2.启动和配置树莓派
	3.安装docker
	4.pull第一个docker镜像
	5.写第一个Dockerfile

###烧录树莓派镜像

使用**Win32DiskImager**将下载好的树莓派镜像烧录到**SD**卡中

###启动和配置树莓派

使用**ssh**登录到树莓派，修改源文件`/etc/apt/sources.list`

1. 先备份 `cp /etc/apt/sources.list /etc/apt/sources.list.bak`
2. 修改内容 `vi /etc/apt/sources.list`为以下内容
	>
	deb http://mirrors.aliyun.com/raspbian/raspbian/ wheezy main non-free contrib
	deb-src http://mirrors.aliyun.com/raspbian/raspbian/ wheezy main non-free contrib

3. `sudo apt-get update`
4. `sudo raspi-config` 选择 resize your filesystem
5. `reboot`


###安装docker
>
sudo apt-get install -y apt-transport-https
wget -q https://packagecloud.io/gpg.key -O - | sudo apt-key add -
echo 'deb https://packagecloud.io/Hypriot/Schatzkiste/debian/ wheezy main' | sudo tee /etc/apt/sources.list.d/hypriot.list
sudo apt-get update
sudo apt-get install -y docker-hypriot
sudo systemctl enable docker

###pull第一个镜像

`sudo docker pull resin/armv7hf-debian`

推荐下载`resin/armv7hf-debian`，这个镜像是arm版的debian，体积小，官方源速度快，命令和Ubuntu基本相似。下载过程中很有可能需要翻墙下载。然后我们就可以依托它来开发我们自己的镜像了。

###写第一个Dockerfile文件
>
	FROM resin/armv7hf-debian:latest
    MAINTAINER JoLiu"joliu@s-an.org"
    RUN apt-get update &&\
        apt-get install -y mysql-server
    RUN service mysql start &&\
        mysql -e"grant all privileges on *.* to 'root'@'%' identified by 'letmein';"&&\
        mysql -e"grant all privileges on *.* to 'root'@'localhost' identified by 'letmein';"&&\
        mysql -u root -pletmein -e"show databases;"
    EXPOSE 3306
    CMD ["/usr/bin/mysqld_safe"]
