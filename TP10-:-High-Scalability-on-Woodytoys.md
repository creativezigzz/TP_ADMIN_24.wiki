# Introduction
Jusqu’ici, nous avons vu des techniques pour rendre notre infrastructure plus robuste aux pannes (en rajoutant de la redondance notemment) et capable de traiter plus de trafique (en rajoutant de la cache, CDN, loadbalancer, … ) maintenant nous allons nous attarder sur la “scalabilité” de notre application en adoptant une structure de microservices. Nous allons aussi mettre en place un messages broker pour permettre une communication assynchrone entre les différents (micro) services. Notez que les techniques peuvent parfois être les même entre les différentes problématique (haute disnonibilité vs haute performance vs haute scalabilité) ce qui est tout à fait normal étant donnée quelle sont fortement liés.

# Microservices

Pour rendre notre application ‘scalable’ on va la diviser en microservices Les microservices étant découplés et indépendants, il est possible de les scaler individuellement en fonction de leur charge respective. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Nous allons tout d'abord diviser nos différents service en 3 parties:
**Products**-**Order**-**Misc**

Nous avons donc modifier otre docker-compose.yml, notre script et notre configuration nginx pour rediriger vers les bons services.
```version: "3.9"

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