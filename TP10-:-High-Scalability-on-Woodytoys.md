# Introduction
Jusqu’ici, nous avons vu des techniques pour rendre notre infrastructure plus robuste aux pannes (en rajoutant de la redondance notemment) et capable de traiter plus de trafique (en rajoutant de la cache, CDN, loadbalancer, … ) maintenant nous allons nous attarder sur la “scalabilité” de notre application en adoptant une structure de microservices. Nous allons aussi mettre en place un messages broker pour permettre une communication assynchrone entre les différents (micro) services. Notez que les techniques peuvent parfois être les même entre les différentes problématique (haute disnonibilité vs haute performance vs haute scalabilité) ce qui est tout à fait normal étant donnée quelle sont fortement liés.

# Microservices

Pour rendre notre application ‘scalable’ on va la diviser en microservices Les microservices étant découplés et indépendants, il est possible de les scaler individuellement en fonction de leur charge respective. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Nous allons tout d'abord diviser nos différents service en 3 parties:
**Products**-**Order**-**Misc**
