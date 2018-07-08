# 使い方
## CentOS 6.3
1. インストール
```bash
yum install -y nginx
```
2. 起動
```bash
service nginx start
chkconfig nginx on
```
3. バーチャルホストの設定
```bash
vim /etc/nginx/conf.d/virtual.conf
```
```conf
server {
  listen 80;
  server_name <DOMAIN_NAME>;
  location / {
    proxy_pass http://127.0.0.1:<PORT_NUMBER>;
  }
}
```
```bash
service nginx restart
```