# Docker Compose で Zabbixを試す

## docker-compose.yml

```yaml
version: '2'
services:
  zabbix-server:
    image: zabbix/zabbix-server-mysql:ubuntu-3.2.3
    environment:
      DB_SERVER_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: password
  zabbix-agent:
    image: zabbix/zabbix-agent:ubuntu-3.2.3
    environment:
      ZBX_SERVER_HOST: zabbix-server
  zabbix-frontend:
    image: zabbix/zabbix-web-nginx-mysql:ubuntu-3.2.3
    environment:
      DB_SERVER_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: password
      ZBX_SERVER_HOST: zabbix-server
      TZ: Asia/Tokyo
    ports:
    - "10000:80"
  mysql:
    image: mysql:5.6.35
    environment:
      MYSQL_ROOT_PASSWORD: password
```

```
$ docker-compose up -d
```

http://locahost:10000

にアクセス

* username: Admin
* password: zabbix

でログイン