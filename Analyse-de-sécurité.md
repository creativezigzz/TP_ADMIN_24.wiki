# Pseudo
Creativezigzz - Lucas Silva  
DelimeThibault - Thibault Delime

# Schéma réseau
![Schéma réseau admin 2](https://github.com/creativezigzz/TP_ADMIN_24/assets/64020049/63a23a77-be9f-4f29-8419-ed23ba7f2306)
Voici un texte explicatif décrivant les connexions permises et bloquées par le pare-feu dans votre infrastructure :
### Texte explicatif
Nous n'utilisons qu'un seul VPS au lieu de 3 car la situation de changement de groupe lors du début d'année à été assez tumultueuse. A cela s'ajoutait un problème d'accès par clé qui ne s'est résolu que bien plus tard. C'est donc sur le VPS de Lucas qu'on a établi à l'adresse 54.37.14.39.

Après avoir installer Docker Engine nous avons décidé de séparé notre réseau en deux sous-réseaux: 
* Le réseau DMZ en **10.0.0.0/24**
* Le réseau DB_Net en **172.16.0.0/24**

Nous avons décidé de ne pas publié le port pour le php ni le port pour la db pour ne pas laisser place à une vulnérabilité accidentelle. Au moins il y a de ports accessibles au mieux c'est. Seul le serveir web peut communiquer avec le serveur PHP via le port 9000 et seul le serveur PHP peut communiquer avec la DB via le port 3306. Le serveur php se retrouve donc entre les deux réseaux servant de passerelle pour que le serveur web puisse intéragir avec la DB.




### **Explication des règles du pare-feu**
Dans notre infrastructure, un pare-feu est déployé pour sécuriser les connexions réseau entre les différents composants. Le pare-feu agit comme une barrière de sécurité en contrôlant le flux de données entrant et sortant de notre réseau, garantissant ainsi la protection des données sensibles et la prévention des attaques potentielles.

Les connexions permises par le pare-feu sont définies pour permettre le bon fonctionnement de tous nos services tout en limitant l'exposition aux menaces externes. Voici un aperçu des connexions permises :+1: : 

* **De l'Internet vers le serveur Nginx** : Le pare-feu autorise les requêtes entrantes depuis l'Internet vers le serveur Nginx sur le port 80, permettant ainsi l'accès à nos sites web hébergés (pour l'instant [notre blog](https://blog.l1-11.ephec-ti.be ),et [notre site web](https://www.l1-11.ephec-ti.be)).
* **Du serveur Nginx vers le serveur PHP** : Les connexions sortantes du serveur Nginx vers le serveur PHP sont autorisées, ce qui permet le traitement des requêtes PHP pour la génération dynamique de contenu web (pour l'instant un affichage des stocks de woodytoys sur [la page products](https://www.l1-11.ephec-ti.be/products.php)).
* **Du serveur PHP vers le serveur MariaDB** : Le pare-feu permet au serveur PHP d'accéder à la base de données MariaDB pour récupérer et stocker des données nécessaires au fonctionnement de nos applications web cfr ci-dessus.
* **Du serveur Nginx vers le serveur Mail** : Les connexions sortantes du serveur Nginx vers le serveur Mail sont autorisées sur le port 25, facilitant ainsi l'envoi et la réception des e-mails.

En revanche, certaines connexions sont bloquées par le pare-feu pour renforcer la sécurité de notre infrastructure et limiter les risques potentiels :-1: :

* **De l'Internet vers les serveurs dans la DMZ** : Les connexions directes depuis l'Internet vers les serveurs situés dans la DMZ sont bloquées pour protéger nos services sensibles contre les attaques externes.
* **De la DMZ vers l'Internet** : Les connexions sortantes depuis la DMZ vers l'Internet sont également bloquées pour éviter toute fuite d'informations sensibles et limiter l'exposition de nos serveurs à des menaces extérieures.
* **Entre les serveurs dans la DMZ et les autres serveurs du réseau interne** : Le pare-feu bloque les connexions entre les serveurs situés dans la DMZ et les autres serveurs du réseau interne (pour le moment que le serveur de la base de donnée) pour empêcher la propagation des attaques à l'intérieur de notre infrastructure.

En résumé, le pare-feu joue un rôle crucial dans la sécurisation de notre infrastructure en contrôlant attentivement les connexions réseau et en limitant l'accès aux ressources sensibles, contribuant ainsi à maintenir un environnement informatique sûr et fiable pour nos utilisateurs et nos services.
# Sécurité

## 1. VPS

### 1.1 Identifier les biens à protéger
* VPS de Lucas
  * IP : 54.37.14.39

* VPS de Thibault
  * IP : 54.37.14.30

### 1.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici la menaces principale : 
* Attaque par force brut sur la connexion SSH

### 1.3 Evaluer les risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| - | ------ | ----------- | ------ | -------------------- | ------------- |
| 1 | Attaque par force brut sur SSH | Moyen | Fort | Elevé | Renforcer la sécurisation de la connexion SSH |

### 1.4 Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
* Changer les ports de connexion SSH
* Désactiver la connexion en mode root
* Se connecter avec un utilisateur avec le moins de droit possible

## 2. Service DNS

### 2.1 Identifier les biens à protéger
* Le serveur DNS. Qui est publié sur le port 53 

### 2.2 Lister les vulnérabilités et menaces pensant sur ces biens
* Attaque DDos (Innondation de données)
* DNS Spoofing (Interpection des données)

### 2.3 Evaluer les risques
| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| - | ------ | ----------- | ------ | -------------------- | ------------- |
| 1 | Attaque DDos | Moyenne | Fort | Moyen | Protections contre le DDos |
| 2 | DNS Spoofing | Faible | Fort | Fort | Utilisation de la norme DNSSEC |

### 2.4 Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
* Mettre en place des protections contre le DDos
* Mise en place de la norme DNSSEC

### 2.5 Prévoir les risques résiduels et organiser la réaction en cas d'accident (détection, réaction, et récupération).
* Mettre en place un système de filtrage de trafic
* Surveiller le trafic DNS du réseau

## 3. Service Web



## 4. Service Mail

### 4.1 Identifier les biens à protéger
* Le serveur DNS. Qui est publié :
  * Port 25 : SMTP
  * Port 143 : IMAP
  * Port 993 : IMAPS

### 4.2 Lister les vulnérabilités et menaces pesant sur ces biens
* Spam
* Phishing

### 4.3 Evaluer les risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| - | ------ | ----------- | ------ | -------------------- | ------------- |
| 1 | Spam | fort | fort | moyen | Filtres anti-spam |
| 2 | Phishing | moyen | élevé | élevé | filtres et sensibilation |

### 4.4 Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
* Filtres anti-spam et anti-phishing
* Sensibiliser les utilisateurs aux phishing

### 4.5 Prévoir les risques résiduels et organiser la réaction en cas d'incident (détection, réaction et récupération)
* Développer un système permettant de détecter les spam ou du phishing
* Développer une réaction automatique lors de détection de spam ou du physhing

