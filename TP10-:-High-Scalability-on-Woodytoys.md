# Introduction
Jusqu’ici, nous avons vu des techniques pour rendre notre infrastructure plus robuste aux pannes (en rajoutant de la redondance notemment) et capable de traiter plus de trafique (en rajoutant de la cache, CDN, loadbalancer, … ) maintenant nous allons nous attarder sur la “scalabilité” de notre application en adoptant une structure de microservices. Nous allons aussi mettre en place un messages broker pour permettre une communication assynchrone entre les différents (micro) services. Notez que les techniques peuvent parfois être les même entre les différentes problématique (haute disnonibilité vs haute performance vs haute scalabilité) ce qui est tout à fait normal étant donnée quelle sont fortement liés.

# Microservices

Pour rendre notre application ‘scalable’ on va la diviser en microservices Les microservices étant découplés et indépendants, il est possible de les scaler individuellement en fonction de leur charge respective. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Nous allons tout d'abord diviser nos différents service en 3 parties:
**Products**-**Order**-**Misc**

Nous avons donc modifier otre docker-compose.yml, notre script et notre configuration nginx pour rediriger vers les bons services.
```yml
version: "3.9"

services:
  db:
    image: thibdel/woody_database:latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    networks:
      - woodytoys_net
    deploy:
      replicas: 2
      restart_policy:
        condition: any

  product_service:
    image: thibdel/woody_api_product:latest
    networks:
      - woodytoys_net
    deploy:
      replicas: 2
      restart_policy: any

  misc_service:
    image: thibdel/woody_api_misc:latest
    networks:
      - woodytoys_net
    deploy:
      replicas: 2
      restart_policy:
      condition: any

  order_service:
    image: thibdel/woody_api_order:latest
    networks:
       - woodytoys_net
    depends_on:
       - product_service
       - misc_service
    deploy:
      replicas: 2
      restart_policy:
      condition: any

#  api:
#    image: thibdel/woody_api:latest
#    restart: always
#    links:
#      - "db"
#    networks:
#      - woodytoys_net
#    deploy:
#      replicas: 2
#      restart_policy:
#        condition: any

  front:
    image: thibdel/woody_front:latest
    networks:
      - woodytoys_net
    depends_on:
      - reverse
    deploy:
      replicas: 2
      restart_policy:
        condition: any

  reverse:
    image: thibdel/woody_rp:latest
    ports:
      - "80:8080"
    networks:
      - woodytoys_net
    deploy:
      replicas: 2
      restart_policy:
        condition: any

  redis:
    image: redis:latest
    networks:
      - woodytoys_net
    deploy:
      replicas: 2
      restart_policy:
        condition: any
  dns:
    image: thibdel/woody_dns:latest
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    networks:
      - woodytoys_net

    deploy:
      replicas: 2
      restart_policy:
        condition: any

networks:
  woodytoys_net:
    driver: overlay
```


Et en second lieu voila le fichier de configuration : 

```server {
  listen 8080;

  location ~ ^/api/misc/(.*)$ {
    proxy_pass http://misc_service:5002;
  }

  location ~ ^/api/products/(.*)$ {
    proxy_pass http://product_service:5003;
  }

  location ~ ^/api/orders/(.*)$ {
    proxy_pass http://order_service:5004;
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}
```

# Communication Assynchrone
Dans le contexte des microservices et de la haute scalabilité, la communication asynchrone (entre les services) joue un rôle crucial.


Ce système (RabbitMQ ou autre) permet de :

* Décloupler vos services: vos microservices deviennent donc plus independant.
* De rendre votre système plus résilent: si l’un des services lache, votre application peut continuer.
* De gérer les pics (temporaire) de demande : car un pic remplis juste la file d’attente sans ‘noyer’ le système.
* D’avoir une scalabilité indépendante: Par exemple un service peut remplire la file et 10 autres peuvent en traiter les messages …

RabbitMQ est un courtier de messages open-source qui permet aux applications de communiquer de manière asynchrone via des files d'attente. Il utilise AMQP pour assurer la fiabilité et la flexibilité dans la gestion des messages entre les services distribués. RabbitMQ supporte diverses langages de programmation grâce à des bibliothèques et plugins, facilitant ainsi l'intégration dans de nombreux environnements de développement. Il est particulièrement utile pour la construction d'applications décentralisées et résilientes, capables de gérer un volume élevé de messages.

Nous allons l'utiliser avec le services de commande : Orders.
En effet les commandes prennent beaucoup de temps mais peuvent se gérer de manière asynchrone. On va utiliser le message broker pour traiter plusieurs commandes en même temps qui seront envoyés au fur et à mesure qu'elles se passent.

LE rôle du producteur sera notre version de rabbitmq : 
```python
import pika
import json
from datetime import datetime
from woody import create_order
from time import sleep

# Connexion à RabbitMQ
connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()

# Déclaration de la file d'attente
channel.queue_declare(queue='order_queue', durable=True)

def send_data_to_queue(data):
    channel.basic_publish(exchange='', routing_key='order_queue', body=json.dumps(data), properties=pika.BasicProperties(delivery_mode=2))

def create_and_send_order(product):
    # Créer une commande en utilisant la fonction create_order du module woody
    order_id = create_order(product)
    # Créer un message à envoyer à la file d'attente
    message = {'order_id': order_id, 'product': product, 'timestamp': str(datetime.now())}
    # Envoyer les données à la file d'attente
    send_data_to_queue(message)

if __name__ == "__main__":
    while True:
        create_and_send_order("Product Example")
        sleep(5)
```

et le consommateur sera la commande dans l'api order : 

```python
from flask import Flask, request
import redis
import woody
from datetime import datetime
import uuid
import pika
import json

app = Flask('order_service')
redis_db = redis.Redis(host='redis', port=6379, db=0)  # Connexion à Redis

# Connexion à RabbitMQ
connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
channel = connection.channel()

# Déclaration de la file d'attente pour s'assurer qu'elle existe et qu'elle est durable
channel.queue_declare(queue='order_queue', durable=True)

def callback(ch, method, properties, body):
    # Traitement des messages consommés
    order_data = json.loads(body)
    order_id = order_data['order_id']
    product = order_data['product']
    timestamp = order_data['timestamp']

    process_order(order_id, product)  # Traitement de la commande

    print(f"Order {order_id} processed successfully at {timestamp}")

# Configuration du consommateur pour écouter la file d'attente
channel.basic_consume(queue='order_queue', on_message_callback=callback, auto_ack=True)

@app.route('/api/orders/do', methods=['GET'])
def create_order():
    # Création d'une commande
    product = request.args.get('product')
    order_id = str(uuid.uuid4())

    # Préparation du message à envoyer
    order_data = {
        'order_id': order_id,
        'product': product,
        'timestamp': str(datetime.now())
    }
    channel.basic_publish(exchange='', routing_key='order_queue', body=json.dumps(order_data), properties=pika.BasicProperties(delivery_mode=2))

    return f"Your process {order_id} has been created"

@app.route('/api/orders/', methods=['GET'])
def get_order():
    # Récupération du statut d'une commande
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)  # Utilisation du module woody pour obtenir la commande
    return f'order "{order_id}": {status}'

def process_order(order_id, order):
    # Traitement de la commande
    status = woody.make_heavy_validation(order)
    woody.save_order(order_id, status, order)

if __name__ == "__main__":
    channel.start_consuming()  # Commence à écouter les messages entrants
    app.run(host='0.0.0.0', port=5004)  # Démarre le serveur Flask


```

# API GATEWAY
Pour protéger notre api il suffit de rajouter deux lignes dans notre reverse proxy et le tour est joué 
```
limit_req_zone $binary_remote_addr zone=client_ip_10rs:1m rate=1r/s;
limit_req_zone $http_apikey        zone=apikey_200rs:1m   rate=200r/s;
```