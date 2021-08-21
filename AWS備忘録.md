# tomcat のインストール
```
yum install tomcat9
yum install tomcat-webapps
```

# RDS(mysql)JDBCのインストール
```
wget http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-8.0.26.tar.gz -O mysql-connector.tar.gz
tar -xvzf mysql-connector.tar.gz
cp mysql-connector-java-8.0.26.jar /usr/share/tomcat/lib/
```
