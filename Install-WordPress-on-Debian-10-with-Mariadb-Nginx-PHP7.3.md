install WordPress on Debian 10 with Mariadb Nginx PHP7.3

一、安装前准备

时区
```
dpkg-reconfigure tzdata
```

locale问题

编辑文件
```
vim ~/.bashrc
```

在最后一行添加
```
export LC_ALL=C
```

最后
```
source ~/.bashrc
```
系统语言：
```
vim /etc/default/locale
```
将以下行添加到区域设置文件：
```
LANG="en_US.UTF-8"
LANGUAGE="en_US:en"
LC_ALL="en_US.UTF-8"
```
添加用户
```
adduser xxx
```
添加到sudo权限、www-data组
```
adduser xxx sudo
usermod -g www-data xxx
```
SSH安全设置
```
vim /etc/ssh/sshd_config
```
1.root禁止ssh登录
```
# Authentication:
PermitRootLogin no
```
2.修改ssh默认端口
```
Port 22 ---》 1-65536 保存，退出
```
3.保持ssh不掉线
```
ClientAliveInterval 60（去掉前面的#）
```
只监听ipv4
```
echo 'AddressFamily inet' | sudo tee -a /etc/ssh/sshd_config
```
重启生效
```
systemctl restart sshd
apt update && apt upgrade -y
```
切换到用户xxx登录  
```
sudo apt install nginx -y

sudo systemctl status nginx
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```
```
sudo apt install php-cgi php-common php-fpm php-pear php-mbstring php-zip php-net-socket php-gd php-xml-util php-gettext php-mysql php-bcmath -y
```
```
sudo vim /etc/php/7.3/fpm/php.ini
sudo vim /etc/php/7.3/cli/php.ini
```

```
cgi.fix_pathinfo去掉前面的;并改值为0
max_execution_time: 1800
memory_limit: 512M  根据vps内存来
post_max_size: 32M
upload_max_filesize: 32M
```
------------------------------------------------------------------
```
sudo sed -i 's/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' /etc/php/7.3/fpm/php.ini
sudo sed -i "s/memory_limit = .*/memory_limit = 512M/" /etc/php/7.3/fpm/php.ini
sudo sed -i "s/upload_max_filesize = .*/upload_max_filesize = 32M/" /etc/php/7.3/fpm/php.ini
sudo sed -i "s/post_max_size = .*/post_max_size = 32M/" /etc/php/7.3/fpm/php.ini
sudo sed -i "s/max_execution_time = .*/max_execution_time = 18000/" /etc/php/7.3/fpm/php.ini
```
```
sudo sed -i 's/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' /etc/php/7.3/cli/php.ini
sudo sed -i "s/memory_limit = .*/memory_limit = 512M/" /etc/php/7.3/cli/php.ini
sudo sed -i "s/upload_max_filesize = .*/upload_max_filesize = 32M/" /etc/php/7.3/cli/php.ini
sudo sed -i "s/post_max_size = .*/post_max_size = 32M/" /etc/php/7.3/cli/php.ini
sudo sed -i "s/max_execution_time = .*/max_execution_time = 18000/" /etc/php/7.3/cli/php.ini
```
--------------------------------------------------------------------
```
sudo systemctl restart php7.3-fpm
sudo systemctl enable php7.3-fpm
```
```
sudo apt install mariadb-server -y

sudo systemctl status mariadb
sudo systemctl stop mariadb
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo systemctl restart mariadb
```
```
sudo mysql_secure_installation
sudo mysql -u root -p
```
```
create database 数据库名;
create user 用户名@localhost identified by '数据库密码';
grant all privileges on 数据库名.* to 用户名@localhost identified by '数据库密码';
flush privileges;
```
退出

exit 或者 \q

建立网站目录
```
sudo mkdir /var/www/wdpress
cd /var/www/wdpress
```
```
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xvzf latest.tar.gz
```
```
sudo chown -R www-data:www-data /var/www/wdpress
```
关闭nginx
```
sudo systemctl stop nginx
```
网站nginx配置
```
sudo vim /etc/nginx/sites-available/wdpress.conf
```
nginx配置文件参考 
```
https://github.com/ewiki/WordPress/blob/master/nginxconfig
```
```
激活网站
```
sudo ln -s /etc/nginx/sites-available/wdpress.conf /etc/nginx/sites-enabled/
```
nginx测试
```
sudo nginx -t
```
重启
```
sudo systemctl restart nginx
sudo systemctl restart php7.3-fpm
```
重给权限
```
sudo chown -R www-data:www-data /var/www/wdpress
```
网页安装

..........................................

安装和配置Let's Encrypt
```
https://certbot.eff.org/lets-encrypt/debianbuster-nginx
```