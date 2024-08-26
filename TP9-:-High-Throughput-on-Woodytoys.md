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

C'est bon ! Notre CDN marche :)

Il ne faut pas oublier de changer,suite à cela, l'image dans le fichier services/front/index.html. En effet le but ici est de voir qu'une image statiquement mise dans un CDN est plus rapide à avoir qu'une image directement téléchargé depuis le front.

# 4. Database
![image](https://github.com/user-attachments/assets/8102b766-358d-4808-a55f-fe37aff70e33)

### Limitations de l'exemple présenté

1. **Problème de performance avec la base de données :**
   - Nous remarquons que la requête pour obtenir le dernier produit est **très lente**. Cela signifie que chaque fois que cette route (`/api/products/last`) est appelée, notre application pourrait être ralentie, ce qui pourrait entraîner des délais pour nos utilisateurs.

2. **Absence de mise en cache :**
   - Nous avons noté dans le commentaire que la mise en cache n'est pas encore implémentée. Cela signifie que chaque fois que quelqu'un demande le dernier produit, la base de données est interrogée à nouveau, même si le résultat pourrait être le même que celui de la requête précédente. Cela peut causer une surcharge inutile sur notre base de données.

3. **Gestion du cache non définie :**
   - Nous n'avons pas précisé la durée de vie du cache. Sans cette information, même si la mise en cache est implémentée, il sera difficile de savoir combien de temps les données en cache doivent être considérées comme valides avant d'être rafraîchies.

### Solutions possibles

1. **Mise en cache des résultats :**
   - Pour améliorer la performance, il serait utile que nous implémentions un mécanisme de cache. Par exemple, nous pourrions stocker le résultat de la requête lente dans un cache pour une durée déterminée comme plus haut. Cela éviterait de refaire la requête lente à chaque appel de l'API.

2. **Optimisation de la requête de base de données :**
   - Il serait également utile que nous examinions pourquoi la requête est lente. Peut-être qu'elle peut être optimisée en utilisant des index, en améliorant le schéma de la base de données, ou en utilisant une autre méthode pour récupérer le dernier produit plus efficacement.

3. **Définition d'une durée de cache appropriée :**
   - Nous devons déterminer combien de temps le cache doit durer. Par exemple, si le produit change rarement, nous pourrions mettre en cache le résultat pendant plusieurs minutes. Si les produits changent fréquemment, la durée du cache doit être plus courte.

4. **Gestion des erreurs :**
   - Il pourrait être intéressant que nous ajoutions une gestion des erreurs au cas où la requête vers la base de données échoue. Cela éviterait que l'API renvoie une erreur brutale à nos utilisateurs.

Ces améliorations devraient permettre de rendre notre API plus rapide et plus fiable pour nos utilisateurs.


