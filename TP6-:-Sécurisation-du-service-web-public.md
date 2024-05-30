# Introduction
La semaine passée, nous avons mis en place un service web public composé de deux virtual hosts, dont l’un utilise des pages générées dynamiquement en exploitant des données dans une base de données.

Nous n’avons cependant jusque là pas considéré les aspects sécurité, nous allons donc nous en préoccuper dans le cadre de ce labo.

Trois aspects sont à considérer dans la sécurisation du web :

* La sécurisation du serveur (hardening)
* La sécurisation des données
* La sécurisation des communications (HTTPS)
A la fin de ce TP, vous devez être capable de :

* configurer de manière sécurisée un serveur web
* mettre en place du HTTPS
* sécuriser une base de données

# Infrastructure du TP5
Pour rappel, suite au TP5, voici l’infrastructure que vous devriez avoir configurée :
![image](https://github.com/creativezigzz/TP_ADMIN_24/assets/64020049/93393e44-62cf-43b8-8b94-736fba8e5a7e)

Votre fichier compose.yml final correspondant à la fin de ce tp devrait ressembler à ceci :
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
  php:
    build: ./php
    volumes:
      - ./nginx/html/:/var/www/html/
    depends_on:
      - mariadb
    env_file:
      - db.env
    networks:
      db_net:
        ipv4_address: 172.16.0.2
      dmz:
        ipv4_address: 10.0.1.3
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
      db_net:
        ipv4_address: 172.16.0.3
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
  db_net:
    ipam:
      driver: default
      config:
        - subnet: 172.16.0.0/24
          gateway: 172.16.0.1
  dmz:
    ipam:
      driver: default
      config:
        - subnet: 10.0.1.0/24
          gateway: 10.0.1.1

```
* Au niveau de la DB, deux éléments supplémentaires ont été rajoutés à des fins d’automatisation :
* * L’utilisation de fichiers de variables d’environnement, dont le contenu est donné ci-dessous, et qui permettent de configurer les comptes utilisateurs et la connectivité à la DB. Nous utilisons ainsi à présent un utilisateur woodytoys, au lieu du compte root utilisé dans le TP5.
* * L’ajout du script SQL dans le répertoire /docker-entrypoint-initdb.d/ du container gérant la base de données : [le container est prévu pour automatiquement exécuter ces scripts au démarrage](https://hub.docker.com/_/mariadb), ce qui nous permet de remplir la DB avec un contenu initial.
Les fichiers .envcontiennent les informations suivantes :
Fichier root.env :
```MARIADB_ROOT_PASSWORD= <votre mot de passe root MariaDB>```

Fichier db.env:
```MARIADB_HOST=mariadb```
```MARIADB_DATABASE=woodytoys```

Quant au fichier PHP, il a été adapté de sorte de pouvoir exploiter ces variables d’environnement pour la configuration de la connexion à la DB :

```php
$dbname = getenv('MARIADB_DATABASE');
$dbhost = getenv('MARIDB_HOST');
```

Notez que pour le moment, nous utilisons toujours l’utilisateur root avec le mot de passe en clair dans le fichier PHP. Nous corrigerons cela prochainement.

# Securisation des données

## Isolation de la base de données
Voir le fichier docker compose plus haut, et remarquer la création d'un deuxieme sous reseau permettant l'isolation de la bdd. le serveur php s'occupe de faire le lien entre le serveur nginx et la BDD.

## Configuration d’un utilisateur non privilégié
Pour définir dans le SGBDP MariaDB un nouvel utilisateur et limiter ses accès, on utilisera ces deux instructions ;
```sql
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```

Attention : pour pouvoir utiliser le nom du container php, il faudra autoriser la résolution de noms dans la configuration mariadb:
```
[mariadb]
disable-skip-name-resolve=1
```

Voila a quoi ressemble notre db.env avec toutes les variables d'environnement.

```env
MARIADB_HOST=mariadb
MARIADB_DATABASE=woodytoys
MARIADB_USER=wt-user
MARIADB_PASSWORD=wt-pwd
```

## Backup de la DB
On va exporter notre db via cette commande:
`$ docker exec <container-name> mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD"'  > /some/path/on/your/host/all-databases.sql
`
# 4. Sécurisation des communications avec HTTPS

Nous allons maintenant nous atteler à la confidentialités entre le client et notre serveur en lui en lui configurant le HTTPS et en utilisants des certificats pour valider les clés publiques utilisées pour le chiffrement. Tout cela sera fait par l'utilisation de l'outil `certbot`

## HTTPS via un certificat auto-signé
Dans un premier temps, nous allons générer un certificat que nous allons signer nous-mêmes grâce à notre clé privée.
Pour créer un certificat, trois étapes sont nécessaires :

1. Créer une paire de clés cryptographiques (format.key)
2. Générer une demande de certificat (format CSR - Certificate Signing Request)
3. Faire signer (ou auto-signer dans ce cas-ci) le certificat. Le résutlat sera au format CRT (Certificate )
Les étapes 1 et 2 peuvent se réaliser en une fois avec la commande OpenSSLsuivante :
```bash
sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr
```
Les options utilisées sont :

* req indique que l’on souhaite obtenir une demande de certificat (CSR)
* l’option nodes demande de ne pas chiffrer la clé privée avec DES (ce qui évite la configuration d’une passphrase, inutilisable par nginx)
* newkey indique qu’on souhaite créer une nouvelle clé pour cette demande de certificat (on aurait pu créer le certificat au départ d’une paire de clés existante)
* keyout permet d’indiquer le nom du fichier qui contiendra la clé
* out indique le fichier contenant la demande de certificat.
 La commande demande l’encodage des informations nécessaires pour la construction du certificat. L’élément le plus important est bien entendu le FQDN, qui doit correspondre à celui de l’hôte qui sera protégé par le certificat.

Il est possible de visualiser les clés et certificats produits :
```
sudo openssl rsa -noout -text -in certificate/nginx-selfsigned.key
sudo openssl req -noout -text -in certificate/nginx-selfsigned.csr

```
Pour auto-signer le certificat, on utilisera la commande suivante :
```
sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt
```
et pour visualiser le certificat obtenu:
```
openssl x509 -noout -text -in certificate/nginx-selfsigned.crt
```
## Configuration de Nginx en HTTPS pour le virtualhost www
Voila à quoi ressemble notre nginx.conf pour l'utilisation de l'https pour le virtual host www:

```conf
events {
}

http {
    # Définition du nouveau format de log
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
        '"$request" $body_bytes_sent';

    ssl_certificate /etc/letsencrypt/live/l1-11.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/l1-11.ephec-ti.be/privkey.pem; # managed by Certbot
   
    server {
        server_name     www.l1-11.ephec-ti.be;
        index           index.html;
        root            /var/www/html/www;

        # Utilisation du nouveau format de log pour les logs d'accès
        access_log /dev/stdout log_per_virtualhost;

        location ~* \.php$ {
		fastcgi_pass 10.0.1.3:9000;
		include fastcgi_params;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	    }
	location / {
    deny 122.194.9.171;
    allow all;
}


    # return 301 https://$host$request_uri;        
    listen 443 ssl; # managed by Certbot
    

    }    
  
    server {
        server_name     blog.l1-11.ephec-ti.be;
        index           index.html;
        root            /var/www/html/blog;

        # Utilisation du nouveau format de log pour les logs d'accès
        access_log /dev/stdout log_per_virtualhost;


    # return 301 https://$host$request_uri;        
    listen 443 ssl; # managed by Certbot
    }

    server {
    if ($host = blog.l1-11.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen  80;
        server_name     blog.l1-11.ephec-ti.be;
    return 404; # managed by Certbot

    }

    server {
    if ($host = www.l1-11.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen  80;
        server_name     www.l1-11.ephec-ti.be;
    return 404; # managed by Certbot

}}

```
## Obtention automatique d’un certificat Let’s Encrypt pour le site www
Configurer votre site en HTTPS avec un certificat signé par Let’s Encrypt en effectuant les opérations suivante :

* Installez certbot et le module nginx : apt install certbot python3-certbot-nginx
* Pour obtenir vos certificats : Lancez dans votre container la commande certbot --nginx -d www.l1-11.ephec-ti.be.
* Examinez les logs dans le fichier /var/log/letsencrypt/letsencrypt.log
Voila notre challenge/record mis dans notre fichier de zone, ce dernier est un certificat wildcard nous permettant d'étendre l'HTTPS également au blog:
`_acme-challenge IN      TXT     "cNKpO0CtZc_wmcg8GZ14aS1VS78WVK-dnGaHziuwd7A"`

### Revocation de certificat
Pour révoquer un certificat voila la commande:
`certbot revoke --cert-name example.com --reason keycompromise`