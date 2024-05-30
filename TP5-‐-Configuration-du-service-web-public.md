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


Vous pouvez vérifier les logs avec la commande docker logs -f web.