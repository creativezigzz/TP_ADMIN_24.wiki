# Pseudo
Creativezigzz - Lucas Silva
# Schéma réseau
![Schéma réseau admin 2](https://github.com/creativezigzz/TP_ADMIN_24/assets/64020049/63a23a77-be9f-4f29-8419-ed23ba7f2306)
Voici un texte explicatif décrivant les connexions permises et bloquées par le pare-feu dans votre infrastructure :
### **Explication des règles du pare-feu**
Dans notre infrastructure, un pare-feu est déployé pour sécuriser les connexions réseau entre les différents composants. Le pare-feu agit comme une barrière de sécurité en contrôlant le flux de données entrant et sortant de notre réseau, garantissant ainsi la protection des données sensibles et la prévention des attaques potentielles.

Les connexions permises par le pare-feu sont définies pour permettre le bon fonctionnement de tous nos services tout en limitant l'exposition aux menaces externes. Voici un aperçu des connexions permises :+1: : 
* **De l'Internet vers le serveur Nginx ** : Le pare-feu autorise les requêtes entrantes depuis l'Internet vers le serveur Nginx sur le port 80, permettant ainsi l'accès à nos sites web hébergés (pour l'instant [notre blog](https://blog.l1-11.ephec-ti.be ),et [notre site web](https://www.l1-11.ephec-ti.be)).
* **Du serveur Nginx vers le serveur PHP** : Les connexions sortantes du serveur Nginx vers le serveur PHP sont autorisées, ce qui permet le traitement des requêtes PHP pour la génération dynamique de contenu web (pour l'instant un affichage des stocks de woodytoys sur [la page products](https://www.l1-11.ephec-ti.be/products.php)).
* **Du serveur PHP vers le serveur MariaDB** : Le pare-feu permet au serveur PHP d'accéder à la base de données MariaDB pour récupérer et stocker des données nécessaires au fonctionnement de nos applications web cfr ci-dessus.
* **Du serveur Nginx vers le serveur Mail** : Les connexions sortantes du serveur Nginx vers le serveur Mail sont autorisées sur le port 25, facilitant ainsi l'envoi et la réception des e-mails.


# Sécurité


