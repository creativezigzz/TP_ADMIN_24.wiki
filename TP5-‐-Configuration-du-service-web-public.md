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
**Configuration du Virtual Host pour PHP **
```nginx
server {
	listen 80;
	server_name www.l1-11.ephec-ti.be;
	index index.html;
	root /var/www/html/www/;
	location ~* \.php$ {
		fastcgi_pass [IP du container PHP]:9000;
		include fastcgi_params;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	}
}
```
et l'ajout du fichier `fastcgi_params`
```nginx
fastcgi_param QUERY_STRING $query_string;
fastcgi_param REQUEST_METHOD $request_method;
fastcgi_param CONTENT_TYPE $content_type;
fastcgi_param CONTENT_LENGTH $content_length;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
fastcgi_param SCRIPT_NAME $fastcgi_script_name;
fastcgi_param REQUEST_URI $request_uri;
fastcgi_param DOCUMENT_URI $document_uri;
fastcgi_param DOCUMENT_ROOT $document_root;
fastcgi_param SERVER_PROTOCOL $server_protocol;
fastcgi_param REQUEST_SCHEME $scheme;
fastcgi_param HTTPS $https if_not_empty;
fastcgi_param GATEWAY_INTERFACE CGI/1.1;
fastcgi_param SERVER_SOFTWARE nginx/$nginx_version;
fastcgi_param REMOTE_ADDR $remote_addr;
fastcgi_param REMOTE_PORT $remote_port;
fastcgi_param SERVER_ADDR $server_addr;
fastcgi_param SERVER_PORT $server_port;
fastcgi_param SERVER_NAME $server_name;
fastcgi_param REDIRECT_STATUS 200;

```
Créez un fichier products.php avec le contenu suivant pour tester :
```php
<?php phpinfo(); ?>

```
## 2.3 Connexion entre l’application web et la base de données

Enfin, nous allons créer un script PHP pour afficher les produits de notre base de données.

Fichier `product.php`
```php
<html>
<style>
      table,
      th,
      td {
        padding: 10px;
        border: 1px solid black;
        border-collapse: collapse;
      }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = '[IP du container db]';
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect, $dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect, "SELECT id, product_name, product_price FROM products");
?>

<table>
<tr>
    <th>Numéro de produit</th>
    <th>Descriptif</th> 
    <th>Prix</th>
</tr>

<?php
while ($row = mysqli_fetch_array($result)) {
    printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>", $row[0], $row[1], $row[2]);
}
?>

</table>
</body>
</html>

```
Avec cette configuration, vous devriez pouvoir accéder à votre catalogue de produits via l'URL l1-11.ephec-ti.be/product.php.