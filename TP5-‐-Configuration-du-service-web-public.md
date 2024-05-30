# Introduction
Ce TP vise à mettre en place un service web public en configurant un serveur web et une base de données. À la fin de ce TP, vous devriez être capable de :

* Configurer un ou plusieurs sites web sur un serveur.
* Mettre en place une base de données pour un site web dynamique.

# Configuration de base d'un serveur web
## Mise en place d'un site web statique
Pour cette partie, nous allons lancer un container nginx avec une configuration basique.

Fichier `docker-compose.yaml` : 


```yaml
version: '1.0'
services:
  dns:
    build: ./bind
    container_name: dns
    restart: always
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - "./bind/data/:/etc/bind/:rw"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
  nginx:
    image: nginx:latest
    container_name: web
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./nginx/html:/var/www/html
      - ./nginx/conf:/etc/nginx
    networks:
      dmz:
        ipv4_address: 10.0.0.3
networks:
  dmz:
    name: dmz
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
          gateway: 10.0.0.1
```


**Fichier ** `/etc/nginx/nginx.conf`

events {}

http {
	server {
	    listen 80;
	    server_name www.l1-11.ephec-ti.be;
	    index index.html;
	    root /var/www/html/www/;
	}
}
`