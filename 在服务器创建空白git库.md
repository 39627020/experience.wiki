### 在服务器创建空白git库
    ZedongdeMacBook-Pro:jiuyuan zedongjiang$ ssh git@10.10.10.90
    Last login: Tue Apr 12 12:18:41 2016 from 10.10.10.118
    [git@centos6 ~]$ cd /data
    [git@centos6 data]$ mkdir test.git
    [git@centos6 data]$ cd test.git
    [git@centos6 test.git]$ git init --bare 
    Initialized empty Git repository in /data/test.git/
  创建以后就可以用git clone git@10.10.10.90:/data/test.git进行克隆。