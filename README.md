# TP Bilan Intermédiaire

ALVESDE ARAUJO HUGO BTS SIO 2

# Installation d’une VM minimaliste par Docker

Il faut d’abord installer docker et docker-compose puis configurer un répertoire pour celui-ci, création de TP-bilan 

## Mise en place du script bash install_docker.sh

```bash
#/!bin/bash
set -e

# Vérification root
if [ "$EUID" -ne 0 ]; then
  echo "Lancer en root (sudo)"; exit 1
fi

# Dépendances
apt-get update
apt-get install -y ca-certificates curl gnupg

# Clé GPG + dépôt officiel Docker
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
> /etc/apt/sources.list.d/docker.list

# Installation (compose = plugin, dernière version)
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

systemctl enable --now docker
docker --version && docker compose version
echo "Docker et Docker Compose installés."
```

![image.png](TP%20Bilan%20Interm%C3%A9diaire/image.png)

cela va nous permettre d’exécuter le fichier pour eviter d’écrire une nouvelle fois les commandes, optimisation du temps.

 

## Mise en place du fichier docker-compose.yml

Il va nous permettre de nous connecter et de créer une base de données pour le Wordpress et le Zabbix, qui en ont besoins pour fonctionner.

```yaml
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
  zabbix_db:
```

Puis effectuer la commande `docker compose config` si cela fonctionne alors il devrait afficher la config sinon il affiche la ligne avec l’erreur.

![image.png](TP%20Bilan%20Interm%C3%A9diaire/image%201.png)

## Lancement des contenairs

Enutilisant la commande `docker compose up -d` .

![image.png](TP%20Bilan%20Interm%C3%A9diaire/image%202.png)

elle va nous permettre de récupérer les images dont on a besoins et de créer les contenairs :

![image.png](TP%20Bilan%20Interm%C3%A9diaire/image%203.png)

# Teste depuis le navigateur

Ip en 192.168.20.63 vers le wordpress ports 8080

![image.png](TP%20Bilan%20Interm%C3%A9diaire/image%204.png)

Puis vers Zabbix en ports 8081 on peut se connecter avec les log Admin et mdp zabbix.

![image.png](TP%20Bilan%20Interm%C3%A9diaire/image%205.png)
