首先确保/etc/rc.d/init.d/mysqld 存在，若用 service mysqld start 能够正常启动，表示服务存在  
（注意：如果是rpm形式安装，相应服务会自动在/etc/rc.d/init.d目录注册的）。 运行命令：  
chkconfig --add mysqld  
运行命令：  

chkconfig --level 345 mysqld on  
重启即可  