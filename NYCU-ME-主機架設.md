# NYCU-ME 主機架設

主機（CentOS Stream 8 上 Bind9 實作 DDNS）

## Bind 建設

安裝 Bind9：
```
# dnf install -y bind bind-utils
```

配置 /etc/named.conf：
```
options {
        listen-on port 53 { 0.0.0.0; };
        directory       "/var/named";
        allow-query     { any; };

        recursion no;

        dnssec-enable yes;
        dnssec-validation yes;

        pid-file "/run/named/named.pid";
        session-keyfile "/run/named/session.key";

        include "/etc/crypto-policies/back-ends/bind.config";
};


logging
{
     channel default-log {
         file "/var/log/named_default.log" versions 10 size 200m;
         severity info;
         print-time yes;
     };
     channel lamer-log {
         file"/var/log/named_lamer.log" versions 3 size 100m;
         severity info;
         print-severity yes;
        print-time yes;
         print-category yes;
     };
    channel query-log {
         file "/var/log/named_query.log" versions 10 size 1000m;
         severity info;
         print-time yes;
     };
    channel security-log {
         file"/var/log/named_security.log" versions 3 size 100m;
        severity info;
        print-severity yes;
        print-time yes;
        print-category yes;
    };
    category lame-servers { lamer-log; };
    category security{ security-log;};
    category queries { query-log;};
    category default { default-log;};
};

include "/etc/named/ddnskey.conf";
include "/etc/named/zones.conf";
```

撰寫 zones.conf：
```
# vim /etc/named/zones.conf

zone "nycu.me" {
    type master;
    file "/var/named/nycu.me.db";

    allow-update { !{ !localhost; any; }; key "ddnskey"; };
    allow-transfer { localhost; };

    key-directory "/etc/named/keys";
    auto-dnssec maintain;
    inline-signing yes;
};
```

生成 ddnskey：
```
# tsig-keygen -a hmac-sha512  ddnskey > /etc/named/ddnskey.conf
```

生成 dnssec 的 ksk 和 zsk：
```
# mkdir /etc/named/keys && cd /etc/named/keys
# dnssec-keygen -r /dev/urandom -f KSK -a ECDSAP256SHA256 -b 4096 -n ZONE nycu.me.
# dnssec-keygen -r /dev/urandom -a ECDSAP256SHA256 -b 1024 -n ZONE nycu.me.
```

預設的 zonefile `/var/named/nycu.me.db`：
```
$ORIGIN .
$TTL 5	; 5 seconds
nycu.me			IN SOA	dns1.nycu.me. admin.nycu.me. (
				2021081315 ; serial
				5          ; refresh (5 seconds)
				30         ; retry (30 seconds)
				1209600    ; expire (2 weeks)
				5          ; minimum (5 seconds)
				)
			NS	ns1.nycu.me.
$ORIGIN nycu.me.
ns1			A	123.193.26.19
```

防火牆：
```
# firewall-cmd --zone=public --permanent --add-port=53/udp
# firewall-cmd --reload
```

啟用 BIND9：
```
# systemctl enable named
# systemctl start named
```

## MySQL

[安裝 MySQL5.7](https://computingforgeeks.com/install-mysql-5-7-on-centos-rhel-linux/)
Q: Why Not MySQL8？ A: 之前 PyMySQL 還無法支援 MySQL8。


啟用：
```
# systemctl enable mysqld
# systemctl start mysqld
```

可以從 log 當中看到臨時的 root 密碼：
```
# grep 'temporary password' /var/log/mysqld.log
[Note] A temporary password is generated for root@localhost: {temporary password}
```

重設 root 密碼以及安全性設定：`mysql_secure_installation`

撰寫資料庫 schema：
```
# vim db.sql
CREATE DATABASE `nycu_me_dns`;
USE `nycu_me_dns`;

GRANT ALL PRIVILEGES ON `nycu_me_dns`.* TO 'nycu_dns'@'%' IDENTIFIED BY '{user_pwd}';
flush privileges;

--
-- Table structure for table `domains`
--

CREATE TABLE `domains` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `userId` varchar(16) NOT NULL,
  `domain` text,
  `regDate` datetime DEFAULT NULL,
  `expDate` datetime DEFAULT NULL,
  `status` tinyint(1) DEFAULT '1',
  PRIMARY KEY (`id`),
  KEY `userId` (`userId`),
  CONSTRAINT `domains_ibfk_1` FOREIGN KEY (`userId`) REFERENCES `users` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=66 DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `records`
--

CREATE TABLE `records` (
  `domain` int(11) NOT NULL,
  `type` char(16) NOT NULL,
  `value` varchar(256) DEFAULT NULL,
  `ttl` int(11) NOT NULL,
  `regDate` datetime DEFAULT NULL,
  `expDate` datetime DEFAULT NULL,
  `status` tinyint(1) DEFAULT '1',
  KEY `domain` (`domain`),
  CONSTRAINT `records_ibfk_1` FOREIGN KEY (`domain`) REFERENCES `domains` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `users`
--

CREATE TABLE `users` (
  `Id` varchar(16) NOT NULL,
  `name` varchar(256) NOT NULL,
  `username` varchar(256) NOT NULL,
  `password` varchar(100) NOT NULL DEFAULT '',
  `status` varchar(16) NOT NULL,
  `email` varchar(256) NOT NULL,
  `limit` int(11) NOT NULL DEFAULT '2',
  PRIMARY KEY (`Id`),
  UNIQUE KEY `id` (`Id`),
  UNIQUE KEY `Id_2` (`Id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
注意 MySQL5.7 預設採用的密碼 policy 還蠻麻煩的，需要有特殊符號還要大小寫字母。


引入資料庫：`mysql -u root -p < db.sql`

設置僅允許本機連線：`echo "bind-address = localhost" >> /etc/my.cnf`

## Flask

安裝 Python：
```
# dnf install -y python3.9
```

安裝 dependency：
```
python3.9 -m pip install -r requirements.txt
```

啟動 service：
```
systemctl enable nycume-api
systemctl start nycume-api
```
注意這邊開 8080，還需要 Nginx 伺服器作 reversed proxy，幫忙上 TLS。


## Nginx 伺服器

此處 Nginx 僅作為 reversed proxy 用。

安裝：
```
# dnf install -y nginx
```

設置 reversed proxy：`vim /etc/nginx/nginx.conf`
```
http{
    ...
    server {
        listen       80 default_server;
        server_name  -;

        location / {
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_pass http://localhost:8080;
        }
    }
}
```


> 一開始遇到問題，查了一下 Log 發現有這個錯誤：
```
2021/08/17 11:47:38 [crit] 30355#0: *1 connect() to 127.0.0.1:8080 failed (13: Permission denied) while connecting to upstream, client: 127.0.0.1, server: -, request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:8080/", host: "localhost"
```
> 發現是 SELinux 的安全機制拒絕了這個 reversed proxy 的行為（事實上在做 NA 作業時候我遇過一模一樣的問題）。
解決方式：`setsebool -P httpd_can_network_relay 1`


設置 TLS：
```
# dnf install certbot python3-certbot-nginx
# certbot --nginx
```

啟用：
```
# systemctl enable nginx
# systemctl start nginx
```

防火牆：
```
# firewall-cmd --zone=public --permanent --add-port=80/tcp
# firewall-cmd --zone=public --permanent --add-port=443/tcp
# firewall-cmd --reload
```
