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
