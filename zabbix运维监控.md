## 安装4.0版本
- yum源安装
```
rpm -Uvh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-release-4.0-1.el7.noarch.rpm
```
- zabbix服务器、客户端、web端安装
```
yum -y install zabbix-server-mysql zabbix-web-mysql zabbix-agent
```
- 创建并初始化数据库，前提安装mysql
```
mysql -uroot -p
mysql> create database zabbix character set utf8 collate utf8_bin;
mysql> grant all privileges on zabbix.* to zabbix@localhost identified by 'password';

zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix
```

- 修改配置

```
/etc/zabbix/zabbix_server.conf 文件，修改mysql数据库密码配置
DBPassword=password 

 /etc/httpd/conf.d/zabbix.conf文件，修改时区
php_value date.timezone Asia/shanghai
# 注意：zabbix web配置中host名一定要与zabbix_agentd.conf 中Hostname一致
修改配置文件
/etc/zabbix/zabbix_agentd.conf
Hostname=xxxx 
# 配置zabbix server地址
ServerActive=47.103.33.214
# 配置zabbix server地址
Server=47.103.33.214
```

- 启动服务
```
# systemctl enable zabbix-server zabbix-agent httpd
# systemctl restart zabbix-server zabbix-agent httpd
```

