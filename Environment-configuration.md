查看有没有安装过：
          yum list installed mysql*
          rpm -qa | grep mysql*
 
查看有没有安装包：
          yum list mysql*
 
安装mysql客户端：
          yum install mysql
 
安装mysql 服务器端：
          yum install mysql-server
2、启动&&停止
 
数据库字符集设置
          mysql配置文件/etc/my.cnf中加入default-character-set=utf8
 
启动mysql服务：
          service mysqld start或者/etc/init.d/mysqld start
开机启动：
          chkconfig -add mysqld，查看开机启动设置是否成功chkconfig --list | grep mysql*
 
          mysqld             0:关闭    1:关闭    2:启用    3:启用    4:启用    5:启用    6:关闭
停止：
          service mysqld stop
2、登录
 
创建root管理员：
          mysqladmin -u root password 123456
