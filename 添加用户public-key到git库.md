### 添加用户public key到git库
#### 客户端生成public key
  在git bash（win环境）或者Terminal里面执行下面语句生成对应的public key
    ssh-keygen -t rsa -C "zedong.jiang@sysssc.com"
  系统会在用户主目录下生成id_rsa和id_rsa.pub文件，打开id_ras.pub文件，需要将public key内容添加到服务器authorized_keys
  中。

    [git@centos6 test.git]$ cd /home/git
    [git@centos6 ~]$ cd .ssh/
    [git@centos6 .ssh]$ vi authorized_keys 


        #tongzehua
        ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDTaeuQvKDQ3F9UjAqzsI1QjiLL98N1fguJwjaebkbn3kb7RgyiYyGw9b/obb3edZ3OTersIjGYp8Q7YeEc0N0uZrrBT7cz+YrSqW3wdggd38nykuIkrbBJWRhnIBxvLC8WmBOH+ku3SGqRbWz7PRW1nAxLKYl9Nm5DRfdv8xouMxNNKoyxloNePrx6TCHrq22FLwitOzJUvgvMzLaFv3wU72/Vvg7nPqL7p8dZu8nBNf/OfIO4UZoacdSlZ8J0CL9RToG7ncafJFtaIvkLU9o49hIOGB/9YJvWu5hFcdVkd7oW1+juwFXECCYyHoSm5QMw1wC9Xlmgo+aE4udwOxoV zehua.tong@sysssc.com

        #shuzhengying
        ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC2QCMjri7z8I/+rtmgmUM7uQjhzQR2OUC84QDknleO004Hfe1d+oceIcCJgmMuT0hbRhRvLAtsZwixRqZ/a9eR9FXVjhJE4h2iS8lkXOc4oV48QPdP9zH32EekIW1I+xTf4T+mR9RNdqMzMwJ99oBpTb0uiqK3f3bHWAKd3t58wsglS7vtAosoP+gplhxj7cKamfA/uU18EhY7csPDz5bRwpDdu3RpF0BXLD8MbMsZX8dd533txREV588flXMiyk5FWkmLqsB2hq/ZqmMlCEotRvA5Uze0eI4knvd1/pAfWkwt/7uHTmXrSPncsfuQCY/J+vGnlO3Mmho/yp27nvWH zhengying.shu@sysssc.com

  添加后ssh git@10.10.10.90，应该不需要输入密码就可以登录进系统。