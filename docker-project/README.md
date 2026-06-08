# Ubuntu Docker VM Project

## Информация о виртуальной машине
\`\`\`
 Static hostname: ubuntu-vm
       Icon name: computer-vm
         Chassis: vm
      Machine ID: 6a462c5b48154c2f87f4803e4723885d
         Boot ID: 838bbd1129c54121be0fa4cc7b14f825
  Virtualization: oracle
Operating System: Ubuntu 22.04.5 LTS
          Kernel: Linux 5.15.0-119-generic
    Architecture: x86-64
\`\`\`

\`\`\`
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:e1:1f:7d brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic enp0s3
       valid_lft 79923sec preferred_lft 79923sec
    inet6 fd17:625c:f037:2:a00:27ff:fee1:1f7d/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 86187sec preferred_lft 14187sec
    inet6 fe80::a00:27ff:fee1:1f7d/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether f2:56:21:d6:3e:7c brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
11: br-91c5d31bebf2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether ce:70:e9:40:68:70 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-91c5d31bebf2
       valid_lft forever preferred_lft forever
    inet6 fe80::cc70:e9ff:fe40:6870/64 scope link
       valid_lft forever preferred_lft forever
18: veth734b12d@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-91c5d31bebf2 state UP group default
    link/ether fe:59:96:52:88:88 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::fc59:96ff:fe52:8888/64 scope link
       valid_lft forever preferred_lft forever
19: veth7504eaf@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-91c5d31bebf2 state UP group default
    link/ether 16:9d:fc:71:f6:d5 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::149d:fcff:fe71:f6d5/64 scope link
       valid_lft forever preferred_lft forever
20: veth73b2b26@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-91c5d31bebf2 state UP group default
    link/ether 3e:e3:d1:6d:70:0a brd ff:ff:ff:ff:ff:ff link-netnsid 2
    inet6 fe80::3ce3:d1ff:fe6d:700a/64 scope link
       valid_lft forever preferred_lft forever
\`\`\`

## Firewall
\`\`\`
sudo ufw status

Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
\`\`\`

## Доступ по SSH
\`\`\`
ssh -p 2222 student@localhost
\`\`\`

## Версии Docker
\`\`\`
Docker version 29.1.3, build 29.1.3-0ubuntu3~22.04.2
Docker Compose version 2.40.3+ds1-0ubuntu1~22.04.1
\`\`\`

## Запуск проекта
\`\`\`bash
cd ~/docker-project
docker compose up -d
\`\`\`

## Статус контейнеров
\`\`\`
NAME          IMAGE                COMMAND                  SERVICE   CREATED             STATUS                       PORTS
nginx-proxy   nginx:alpine         "/docker-entrypoint.…"   nginx     About an hour ago   Up About an hour             0.0.0.0:80->80/tcp, [::]:80->80/tcp
postgres-db   postgres:15-alpine   "docker-entrypoint.s…"   db        About an hour ago   Up About an hour (healthy)   5432/tcp
whoami-app    traefik/whoami       "/whoami"                app       About an hour ago   Up About an hour             80/tcp
\`\`\`

## Проверка доступности
\`\`\`
HTTP/1.1 200 OK
Server: nginx/1.31.1
Date: Mon, 08 Jun 2026 22:01:05 GMT
Content-Type: text/plain; charset=utf-8
Content-Length: 186
Connection: keep-alive
\`\`\`

## Проверка персистентности БД
\`\`\`bash
# Создание тестовой таблицы
docker exec -it postgres-db psql -U student -d mydatabase -c "CREATE TABLE test (id int);"

CREATE TABLE

# Перезапуск
docker compose restart

[+] Restarting 3/3
 ✔ Container postgres-db  Started                                                                                  3.1s
 ✔ Container nginx-proxy  Started                                                                                  3.1s
 ✔ Container whoami-app   Started  

# Проверка сохранения данных
docker exec -it postgres-db psql -U student -d mydatabase -c "\dt"

            List of relations
 Schema |     Name     | Type  |  Owner
--------+--------------+-------+---------
 public | test         | table | student
 public | test_persist | table | student
(2 rows)
\`\`\`

## Доступ из браузера
http://localhost:8080
