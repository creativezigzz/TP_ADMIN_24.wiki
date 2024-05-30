# Introduction
Ce TP vise à mettre en place un service web public en configurant un serveur web et une base de données. À la fin de ce TP, vous devriez être capable de :

* Configurer un ou plusieurs sites web sur un serveur.
* Mettre en place une base de données pour un site web dynamique.

# Configuration de base d'un serveur web
## Mise en place d'un site web statique
Pour cette partie, nous allons lancer un container nginx avec une configuration basique.

Fichier `docker-compose.yaml` : 


```yaml
services:
  nginx:
    build: ./nginx
    volumes:
      - ./nginx/html/:/var/www/html/
      - ./nginx/config:/etc/nginx
      - ./nginx/letsencrypt:/etc/letsencrypt
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - php
    networks:
      dmz:
        ipv4_address: 10.0.1.2
  dns:
    build: ./bind
    container_name: dns
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    networks:
      dmz:
        ipv4_address: 10.0.1.4
networks:
  dmz:
    ipam:
      driver: default
      config:
        - subnet: 10.0.1.0/24
          gateway: 10.0.1.1

  
```


**Fichier** `/etc/nginx/nginx.conf`
```nginx
events {}

http {
	server {
	    listen 80;
	    server_name www.l1-11.ephec-ti.be;
	    index index.html;
	    root /var/www/html/www/;
	}
}
```
Vous devez également placer un fichier `index.html` dans le dossier correspondant.

## Virtual Hosting

Pour ajouter un deuxième site web, nous allons utiliser le virtual hosting.

**Modification du fichier** `/etc/nginx/nginx.conf`
```nginx
events {}

http {
    server {
        listen 80;
        server_name www.l1-11.ephec-ti.be;
        index index.html;
        root /var/www/html/www;
    }
    server {
        listen 80;
        server_name blog.l1-11.ephec-ti.be;
        index index.html;
        root /var/www/html/blog;
    }
}

```
## Logging
Pour distinguer les logs de chaque virtual host, nous allons définir un nouveau format de logs.

Ajout au fichier /etc/nginx/nginx.conf
```nginx
http {
log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
...
}


```


Vous pouvez vérifier les logs avec la commande `docker logs -f nginx`

# Serveur Web dynamique

## Installation de la base de données
Nous allons initialiser une bdd(base de données) MariaDB.

**Ajout au fichier docker-compose**
```yaml
mariadb:
    image: mariadb:11.1
    restart: always
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    networks:
      dmz:
        ipv4_address: 10.0.1.6
```
Ensuite, installez le client MariaDB sur votre VPS et connectez-vous à la base de données :
```bash
sudo apt install mariadb-client
mysql -h 1 -u root -pmypass
```

Fichier woodytoys.sql
```sql
USE woodytoys;

CREATE TABLE products (
    id mediumint(8) unsigned NOT NULL auto_increment,
    product_name varchar(255) default NULL,
    product_price varchar(255) default NULL,
    PRIMARY KEY (id)
) AUTO_INCREMENT=1;

INSERT INTO products (product_name, product_price) VALUES 
("Set de 100 cubes multicolores","50"),
("Yoyo","10"),
("Circuit de billes","75"),
("Arc à flèches","20"),
("Maison de poupées","150");
```
Exécutez le script SQL :
```bash
mysql -h <IP du container MariaDB> -u root -pmypass < woodytoys.sql

```
## Premier script PHP

Nous allons ajouter la capacité d'exécuter des scripts PHP sur notre serveur nginx.

**Fichier Dockerfile pour PHP**
```Dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
```
Ajout au fichier `docker-compose.yaml`
```yaml
php:
    build: ./php
    volumes:
      - ./nginx/html/:/var/www/html/
    depends_on:
      - mariadb
    env_file:
      - db.env
    networks:
      dmz:
        ipv4_address: 10.0.1.3

```