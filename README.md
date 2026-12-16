# TP-Bilan

# Installation Docker
#!/bin/bash

apt-get update && apt-get install -y curl && curl -fsSL https://get.docker.com | sh

# Installation Docker compose

services:
  wp-db:
    image: mariadb:11
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp
      MYSQL_PASSWORD: wp@2026
      MYSQL_ROOT_PASSWORD: root@2026
    volumes: [wp_db:/var/lib/mysql]

  wordpress:
    image: wordpress:latest
    restart: unless-stopped
    depends_on: [wp-db]
    ports: ["8080:80"]          # WordPress -> http://IP:8080
    environment:
      WORDPRESS_DB_HOST: wp-db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: wp@2026
    volumes: [wp_data:/var/www/html]

  zabbix-db:
    image: mysql:8.0
    restart: unless-stopped
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_bin --log_bin_trust_function_creators=1 --skip-log-bin
    environment:
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbix@2026
      MYSQL_ROOT_PASSWORD: root@2026
    volumes: [zabbix_db:/var/lib/mysql]
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot -proot@2026 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  zabbix-server:
    image: zabbix/zabbix-server-mysql:ubuntu-7.0-latest
    restart: unless-stopped
    depends_on:
	    zabbix-db:
		    condition: service_healthy
    ports: ["10051:10051"]
    environment:
      DB_SERVER_HOST: zabbix-db
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbix@2026

  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:ubuntu-7.0-latest
    restart: unless-stopped
    depends_on: [zabbix-server]
    ports: ["8081:8080"]        # Zabbix -> http://IP:8081
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: zabbix-db
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: zabbix@2026
      PHP_TZ: Europe/Paris

volumes:
  wp_db:
  wp_data:
	zabbix_server:
