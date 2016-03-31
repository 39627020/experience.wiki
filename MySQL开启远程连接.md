用root账号连接mysql数据库。

    >mysql -uroot -proot
    >use mysql
    >GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root' WITH GRANT OPTION;
    >flush privileges;