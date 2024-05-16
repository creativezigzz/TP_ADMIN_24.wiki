# TP8 : Docker Swarm & High availability

Étant donné que nous ne sommes que 2 dans notre groupe, nous ne disposons que de 2 VPS.
* Lucas : 54.37.14.39
* Thibault : 54.37.14.10

Afin d'avoir une lisibilité accrue, nous avons renommé nos VPS :
```
sudo hostnamectl set-hostname vpsigzz # Pour Lucas
sudo hostnamectl set-hostname vpsthibs # Pour Thibault
```

## 1. Publier une image Docker sur dockerHub

### 1.1 Construire votre image docker

Nous avons pris le dockerfile donné dans le TP.
Nous avons ensuite créer un build de ce file 
```
docker build -t thibdel/imgswarm:1.0
``` 

### 1.2 Publication de votre Image Docker

Une fois connecté grâce à la commande `docker login`  
Il suffit de `push` l'image sur Docker Hub 
```
docker push thibdel/imgswarm:1.0
```

## 2. Mise en place de votre Swarm

### 2.1 Initialisation

Voici la commande afin d'initialiser un Swarm sur le VPS : `docker swarm init`  
Une fois l'initialisation faite, docker nous renvoi un token qu'il faut ensuite mettre dans les autres VPS avec la commande : 
```
docker swarm join <token>
```

### 2.2 Gestion des Nodes

Il y a 2 possibilités de node : `worker` ou `manager`.  

- Pour lister des nodes : `docker node ls`
- Pour passer un node en mode `manager` : `docker node promote` (si il est en mode worker à la base) 
- Pour passer un node en mode en `worker` : `docker node demote` (si il est en mode manager à la base)

### 2.3 Docker Service

Afin qu'un service tourne sur plusieurs node, il faut créer un service avec plusieurs replicas (2 dans notre cas) :
```
docker service create --name web -p 8080:80 --replicas 2 thibdel/imgswarm:1.0
```
Si un des VPS crash l'autre VPS prend le relais et devient le Leader des managers.

Si nous voulons **mettre à jour** nos services, il y a plusieurs possibilités :
```
docker service scale <votre_service>=3 pour que votre_service passe à 3 replica 

  ou

docker service update --image=<votre_nouvelle_image> <votre_service> pour une MAJ de l'image
```

### 2.4 Résumé des commandes

`docker swarm` pour créer et rejoindre le cluster

`docker node` pour gérer les nœuds constituant le cluster

`docker service` pour gérer les services tournant sur votre cluster

## DNS Round Robin

Le DNS Round Robin consiste à avoir plusieurs RR de type A dans notre FQDN.  
Il suffit donc d'ajouter l'IP des VPS que l'on veut ajouter dans le fichier de zone.
```
www             IN      A       54.37.14.39 ; VPS Igzz
www             IN      A       54.37.14.10 ; VPS Thib
```
