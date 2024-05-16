# 1.1 Woodytoys sur Swarm

Nous avons un `docker-compose.yml` donné. Mais il faut l'adapter car un docker compose est très pratique pour une phase de développement mais rencontre des difficultés quand on veut l'utiliser dans un Swarm.

En effet, pour être utilisé dans un Swarm, les images doivent être préalablement construites et rendues disponibles sur un registre Docker (Docker Hub). Il y a plusieurs raisons pour lesquelles la construction d'images directement à partir des fichiers Dockerfile ne fonctionne pas bien avec Docker Swarm :

1. **Distribution des fichiers Dockerfile** : Les fichiers Dockerfile et les contextes de construction peuvent ne pas être accessibles à tous les nœuds du cluster, ce qui rendrait difficile la construction simultanée sur différents nœuds.
2. **Incohérence des images** : Chaque nœud dans le cluster pourrait construire une image légèrement différente en raison de différences dans l'environnement de construction. Cela pourrait conduire à des incohérences dans le déploiement et la gestion des applications.
3. **Performance et Scalabilité** : La construction d'images sur chaque nœud du cluster peut entraîner des problèmes de performance et de scalabilité, en particulier sur des clusters de grande taille.

Pour lancer le stack en local (sans swarm) nous avons lancé ceci :
```
docker compose up --build
```

Nous pouvons voir que la page prend 19 secondes lors du premier chargement.

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/daec6258-0745-4eb6-9ad4-c9b9dddaeacf)

Une fois en cache, la page ne prend plus que 2 secondes de chargement.

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/3f39ee1c-f306-41de-970a-f2a0b7bf8c6d)

Lors de l'utilisation de `time wget -r <url>`, nous pouvons voir que nous avons les mêmes données.

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/1263ca97-b741-4f0b-ba34-86ca8bb31f3b)

Lors de l'utilisation de `wget`, le fichier `index.html` et l'image d'arrière-plan se mettent dans un dossier (IP du VPS). Ce qui fait office de cache.

Nous avons modifié le fichier `build_push.sh` afin que la publication des images se fasse sur notre Docker Hub personnel.

```sh
#/bin/bash

set -e

default_version="3"
version=${1:-"$default_version"}


docker build -t thibdel/woody_api:"$version" api
docker tag thibdel/woody_api:"$version" thibdel/woody_api:latest

docker build -t thibdel/woody_rp:"$version" reverse-proxy
docker tag thibdel/woody_rp:"$version" thibdel/woody_rp:latest

docker build -t thibdel/woody_database:"$version" database
docker tag thibdel/woody_database:"$version" thibdel/woody_database:latest

docker build -t thibdel/woody_front:"$version" front
docker tag thibdel/woody_front:"$version" thibdel/woody_front:latest


# avec le "set -e" du début, je suis assuré que rien ne sera pushé si un seul build ne c'est pas bien passé

docker push thibdel/woody_api:"$version"
docker push thibdel/woody_api:latest

docker push thibdel/woody_rp:"$version"
docker push thibdel/woody_rp:latest

docker push thibdel/woody_front:"$version"
docker push thibdel/woody_front:latest

docker push thibdel/woody_database:"$version"
docker push thibdel/woody_database:latest
```

Nous allons donc modifier le `docker-compose.yml` pour remplacer toutes les instructions **build** par les images docker pré-construites stockées sur Docker Hub.

![image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/36982504-0c69-496e-b1e1-3f620b2de8f9)

Après première modification du `docker-compose`, nous avons lancé un docker stack.
```
docker stack deploy -c docker-compose.yml woody
```

Dans l'ensemble, bien que l'augmentation du nombre de réplicas puisse avoir des avantages en termes de répartition de la charge de travail et de tolérance aux pannes, elle ne résoudra pas les limitations fondamentales liées à la construction d'images Docker localement sur chaque nœud d'un cluster Docker Swarm.

![image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/e5ab40db-2ef8-4505-a9b3-fa10d147e5f9)

Après recherche avec ChatGPT, pour le `healthchecks` et `placement constraint`.

![image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/ca8552b4-d7a5-44dd-a368-061e13c843f8)

**Ne fonctionne pas**  
Dans le fichier `docker-compose.yml`, dans le service API, nous avons ajouté :

```yaml
healthcheck:
       test: ["CMD", "curl", "-f", "http://54.37.14.39:8080/health"]
       interval: 30s
       timeout: 10s
       retries: 3
```

Dans le fichier `api/main.py`, nous avons ajouté la fonction `health` afin de 

# 2. Mise en place d'un cache 

Afin d'incorporer `redis`, nous devons modifier le `docker-compose.yml`.

```yml  
redis:
    image: redis:latest
    networks:
      - woodytoys_net
    deploy:
      replicas: 3
      restart_policy:
        condition: any
```

Et également le fichier `api/main.py`

```py
redis_db = redis.Redis(host='redis', port=6379, db=0)

@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    # TODO TP9: cache ?
    name = request.args.get('name')
    r = woody.make_some_heavy_computation(name)
    # on rajoute la date pour pas que le resultat ne soit mis en cache par le browser
    return f'{datetime.now()}: {r}'

@app.route('/api/misc/heavy_cache', methods=['GET'])
def get_heavy_cache():
    name = request.args.get('name')
    value = redis_db.get(f'{name}')
    if value:
        return value
    r = woody.make_some_heavy_computation(name)
    redis_db.setex(f'{name}', 60,f'{r}')
    # on rajoute la date pour pas que le résultat ne soit mis en cache par le browser
    return f'{datetime.now()}: {r}'
```

Sans cache :

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/e29646ce-d8b8-4176-a14a-ff20787f4096)

Avec cache :

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/c0eb2956-ed33-4c01-961a-1d62db9a10b2)

Le cache permet d'améliorer le temps de chargement de 5s à 34ms.

# 3. CDN

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/19f40679-2d3d-455d-9cc9-23ae589cf665)

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/ab74c231-ecf8-44c3-91a2-0be27ee38cc4)

$ORIGIN ephec-ti.be.  
cdn.l1-12 CNAME cl-gl9895d53c.gcdn.co.

![Image](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/fc092dbc-5543-4a43-ba36-396e0f4baef9)

Il faut patienter une petite minute pour que cela soit pris en compte sur le site.

Suite à un petit bug, on a choisi le cdn.l1-12.ephec-ti.be et non le l1-11.

Il ne faut pas oublier de changer,suite à cela, l'image dans le fichier services/front/index.html. En effet le but ici est de voir qu'une image statiquement mise dans un CDN est plus rapide à avoir qu'une image directement téléchargé depuis le front.

# 4. Database

Le **sharding** est une méthode pour diviser une base de données en plusieurs parties, appelées "shards", afin de répartir la charge de travail. Il existe deux types de sharding : horizontal et vertical. Le sharding horizontal divise les lignes de données sur différents serveurs, tandis que le sharding vertical divise les colonnes.

**Avantages :**

- **Évolutivité** : permet de gérer de grandes quantités de données et de trafic.
- **Rapidité** : permet de traiter plus d'informations par seconde.
- **Sécurité** : réduit les risques en répartissant les données sur plusieurs serveurs.
- **Coût** : peut être moins cher qu'un gros serveur unique.

**Inconvénients :**

- **Complexité** : la mise en place et la gestion du sharding peuvent être complexes.
- **Perte de données** : une mauvaise implémentation peut entraîner la perte de données.
- **Déséquilibre** : les fragments peuvent être déséquilibrés, entraînant des problèmes de performance.
- **Sécurité** : la multiplication des serveurs peut augmenter les risques de cyberattaques.

**Particularités :**

- **Shard Key** : une clé de partition est utilisée pour accéder aux données.
- **Transformation des données** : des transformations du modèle de données peuvent être nécessaires.
- **Jointures** : les jointures entre les tables doivent être effectuées à partir de la même clé de partition.
