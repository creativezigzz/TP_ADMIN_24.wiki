# Pseudo

Creativezigzz - Lucas Silva

DelimeThibault - Thibault Delime

# Schéma réseau

![schéma réseeau](https://github.com/user-attachments/assets/0457f792-71c2-444f-badc-489f646279a3)


### Explication du Schéma

Nous avons opté pour un seul VPS, ici identifié comme "VPS - Lucas" avec l'adresse IP publique **54.37.14.39**. Ce choix permet une gestion simplifiée et une meilleure coordination du projet, notamment via GitHub, où tout le code reste centralisé et toujours à jour sur un seul utilisateur.

Dans ce schéma, les ports pour le PHP et la base de données ne sont pas exposés publiquement. Cette décision a été prise dans un souci de sécurité pour réduire la surface d'attaque de notre infrastructure. Cependant, ces conteneurs restent accessibles au sein du réseau interne. Par exemple, pour accéder à la base de données, le serveur web communique avec le serveur PHP via le port **9000**, puis ce dernier communique avec la base de données via le port **3306**. Cela garantit que la base de données n'est pas directement accessible depuis l'extérieur.

Nous avons créé deux sous-réseaux :

- **DMZ** avec une plage d'adresses **10.0.0.0/24**
- **DB_NET** avec une plage d'adresses **172.16.0.0/24**

Pour permettre la communication entre la base de données et le serveur web, le serveur PHP est configuré pour fonctionner dans les deux réseaux, agissant comme une passerelle. Dans le réseau **DMZ**, il a l'adresse IP **10.0.0.3**, et dans le réseau **DB_NET**, son adresse IP est **172.16.0.3**.

Cette façon de faire renforce la sécurité de l'infrastructure en isolant les différents services tout en ayant une connectivité entre eux qui est nécessaire pour leurs bon fonctionnement.

# Sécurité

## 1. VPS

### 1.1 Identifier les biens à protéger

Étant donné que nous ne sommes que 2 dans le groupe, nous avons 2 VPS.

- VPS de Lucas
    - IP : 54.37.14.39
- VPS de Thibault
    - IP : 54.37.14.30

### 1.2 Lister les vulnérabilités et menaces pesant sur ces biens

- **Attaques par force brute** sur la connexion SSH
- **Vulnérabilités des logiciels installés** : Utilisation de versions obsolètes ou non sécurisées des logiciels installés sur les VPS.
- **Exploitation des vulnérabilités des services exposés** : Les services exposés sur Internet (comme un serveur web ou une base de données) peuvent présenter des vulnérabilités.
- **Vulnérabilités spécifiques à Docker :** Les conteneurs Docker peuvent présenter des vulnérabilités, notamment des failles dans les images utilisées par exemple
- **Attaques par déni de service (DoS/DDoS)** : Tentatives de saturer les ressources du VPS pour le rendre indisponible.
- **Intrusion dans le VPS** : Tentatives d'accès non autorisé au VPS via des failles de sécurité ou des mauvaises configurations.

### 1.3 Évaluer les risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| --- | --- | --- | --- | --- | --- |
| 1 | Attaque par force brute sur la connexion SSH | Moyen | Fort | Élevé | Renforcer la sécurisation de la connexion SSH : utiliser des clés SSH, changer le port par défaut, et limiter les tentatives de connexion. |
| 2 | Vulnérabilités des logiciels installés | Moyen | Fort | Élevé | Assurer des mises à jour régulières et une gestion rigoureuse des patchs de sécurité pour tous les logiciels installés. |
| 3 | Exploitation des vulnérabilités des services exposés | Faible | Fort | Moyen | Sécuriser les services exposés par des configurations appropriées, utiliser des pare-feu, et limiter l'accès uniquement aux adresses IP autorisées. |
| 4 | Vulnérabilités spécifiques à Docker | Faible | Élevé | Moyen | Utiliser des images Docker sécurisées et vérifiées, maintenir une configuration de sécurité stricte pour les conteneurs, et appliquer des mises à jour régulières. |
| 5 | Attaques par déni de service (DoS/DDoS) | Moyen | Élevé | Élevé | Mettre en place des protections contre les attaques DDoS, utiliser des services de mitigation et limiter les requêtes excessives. |
| 6 | Intrusion dans le VPS | Faible | Très élevé | Moyen | Utiliser des systèmes de détection d'intrusion (IDS), effectuer des audits réguliers de sécurité et configurer des accès sécurisés. |

### 1.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

- **Changer les ports de connexion SSH** : Pour réduire le risque d'attaque par force brute.
- **Désactiver la connexion en mode root** : Pour limiter les privilèges en cas de compromission.
- **Se connecter avec un utilisateur avec le moins de droit possible** : Pour minimiser l'impact en cas d'intrusion.
- **Mises à jour régulières des logiciels** : Pour corriger les vulnérabilités connues.
- **Surveillance des conteneurs Docker** : Pour détecter les vulnérabilités et les attaques potentielles

### 1.5 Prévoir les risques résiduels et organiser la réaction en cas d'incident (détection, réaction et récupération)

- **Surveillance continue** : Mettre en place un système de surveillance des logs et des accès au VPS.
- **Réponse rapide** : Développer un plan de réponse en cas de compromission, incluant des étapes pour isoler le VPS affecté.

## 2. Service DNS

### 2.1 Identifier les biens à protéger

- **Serveur DNS :** exposé sur le port 53
- **Caches DNS**

### 2.2 Lister les vulnérabilités et menaces pesant sur ces biens

- **Attaque DDoS (Inondation de données)** : Surcharge du serveur DNS avec un volume massif de requêtes, le rendant incapable de répondre aux demandes légitimes.
- **DNS Spoofing (Usurpation d'identité DNS)** : Technique où un attaquant envoie des réponses DNS falsifiées pour tromper les résolveurs DNS, redirigeant les utilisateurs vers des sites malveillants ou interceptant des données.
- **Cache Poisoning (Pollution du cache DNS)** : Injection de données falsifiées dans le cache d'un serveur DNS, ce qui peut entraîner des redirections non autorisées vers des sites compromis.

### 2.3 Évaluer les risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| --- | --- | --- | --- | --- | --- |
| 1 | Attaque DDoS | Moyenne | Fort | Moyen | Protections contre le DDoS, pare-feu |
| 2 | DNS Spoofing | Faible | Fort | Fort | Utilisation de DNSSEC |
| 3 | Cache Poisoning | Faible | Élevé | Moyen | Activation de DNSSEC, validation des réponses DNS |

### 2.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

- **Mise en place de la norme DNSSEC** : Pour garantir l'authenticité des réponses DNS et prévenir le cache poisoning.
- **Configuration sécurisée des serveurs DNS** : Limiter les types de requêtes autorisées, éviter les configurations par défaut qui peuvent être exploitées.
- **Mise en place de protections contre le DDoS** : Utilisation de pare-feu et de services anti-DDoS pour filtrer le trafic malveillant.

### 2.5 Prévoir les risques résiduels et organiser la réaction en cas d'accident (détection, réaction, et récupération)

- **Surveillance des requêtes DNS** : Mise en place d'un système de monitoring pour détecter des comportements anormaux.
- **Plan de réponse en cas d'attaque** : Avoir des procédures pour basculer rapidement vers des serveurs de secours en cas de panne ou d'attaque.

## 3. Service Web

### 3.1 Identifier les biens à protéger

- Serveur Web (Nginx/Apache) hébergeant les sites web publics ([blog](https://blog.l1-11.ephec-ti.be/) et [web](https://www.l1-11.ephec-ti.be/))
    - port 80 pour HTTP
    - port 443 pour HTTPS
- Serveur PHP pour le traitement des requêtes.
- Base de données MariaDB.

### 3.2 Lister les vulnérabilités et menaces pesant sur ces biens

- **Injection SQL** : Exploitation des failles dans les formulaires web.
- **Cross-Site Scripting (XSS)** : Injection de scripts malveillants dans les pages web.
- **Attaques par déni de service (DoS/DDoS)** : Saturation du serveur web par un grand nombre de requêtes pour le rendre indisponible.

### 3.3 Evaluer les risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| --- | --- | --- | --- | --- | --- |
| 1 | Injection SQL | Moyen | Très élevé | Très élevé | Utilisation de requêtes préparées et d'ORM, validation des entrées utilisateurs |
| 2 | Cross-Site Scripting (XSS) | Moyen | Élevé | Élevé | Validation et échappement des données, mise en place de Content Security Policy (CSP) |
| 3 | Attaques par DoS/DDoS | Moyen | Élevé | Élevé | Utilisation de services de protection DDoS, limitation du nombre de requêtes par adresse IP |

### 3.4 Choisir et mettre en oeuvre des contre-mesures pour contrer les risques

- **Injection SQL** : utiliser des ORM (Object-Relational Mapping).
- **Cross-Site Scripting (XSS)** : Sécurisation des configurations des serveurs.
- **Attaques DoS/DDoS** : Utiliser des services de protection contre les attaques DDoS, configurer des limites de taux (rate limiting) sur les serveurs, et déployer un système de détection d'intrusion (IDS).

### 3.5 Prévoir les risques résiduels et organiser la réaction en cas d'accident (détection, réaction, et récupération).

- **Surveillance** : Mettre en place un système de surveillance continue des logs d'accès et d'erreurs des serveurs web.
- **Réaction** : Développer un plan de réponse rapide en cas d'incident incluant la notification des utilisateurs affectés et la mise en œuvre de correctifs immédiats.
- **Récupération** : Mettre en place un plan de reprise après sinistre incluant des sauvegardes régulières des bases de données et une procédure pour restaurer les services rapidement.

## 4. Service Mail

### **4.1 Identifier les biens à protéger**

- **Serveur Mail** : Le serveur chargé de la gestion des courriels, incluant l’envoi, la réception et le stockage des messages.
    - **Port 25 (SMTP)** : Envoi de courriels.
    - **Port 143 (IMAP)** : Accéder aux courriels stockés sur le serveur.
    - **Port 993 (IMAPS)** : Version sécurisée d’IMAP utilisant SSL/TLS pour protéger les communications.
- **Bases de données de messagerie** : Contiennent les informations de configuration du serveur de messagerie, les comptes utilisateurs, et les métadonnées des messages.
- **Files d’attente de messagerie** : Zones où les messages sont stockés temporairement en attente d’être envoyés ou remis, ainsi que les journaux de traitement des courriels.
- **Certificats de sécurité** : Certificats SSL/TLS utilisés pour sécuriser les communications entre le serveur de messagerie et les clients de messagerie, ainsi que pour authentifier le serveur.

### 4.2 Lister les vulnérabilités et menaces pesant sur ces biens

- **Spam** : Envoi massif de courriels, pouvant surcharger le serveur et altérer la qualité du service.
- **Phishing** : Tentatives d’usurpation d’identité par le biais de courriels trompeurs pour obtenir des informations sensibles des utilisateurs.
- **Relais ouvert (Open Relay)** : Le serveur de messagerie pourrait être utilisé comme relais pour envoyer du spam, s’il n’est pas configuré correctement.
- **Exploitation de vulnérabilités des protocoles (SMTP, IMAP, IMAPS)** : Failles potentielles dans les protocoles utilisés qui pourraient permettre des accès non autorisés.
- **Usurpation d'identité (Email Spoofing)** : Envoi de courriels en utilisant une fausse identité pour tromper les destinataires.
- **Attaques par force brute sur les comptes de messagerie** : Tentatives répétées pour deviner les mots de passe des comptes de messagerie.

### 4.3 Évaluer les risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-Mesure |
| --- | --- | --- | --- | --- | --- |
| 1 | Spam | Fort | Fort | Moyen | Filtres anti-spam |
| 2 | Phishing | Moyen | Élevé | Élevé | Filtres anti-phishing, sensibilisation des utilisateurs |
| 3 | Relais ouvert | Faible | Très élevé | Élevé | Configuration correcte pour refuser le relais non autorisé |
| 4 | Exploitation des vulnérabilités des protocoles | Faible | Très élevé | Élevé | Mise à jour régulière des logiciels, activation des protocoles sécurisés (TLS) |
| 5 | Email Spoofing | Faible | Fort | Moyen | Mise en place de SPF, DKIM, et DMARC pour l'authentification des emails |
| 6 | Attaques par force brute sur les comptes | Moyen | Élevé | Élevé | Limitation des tentatives de connexion, activation de l'authentification à deux facteurs (2FA) |

### 4.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

- **Filtres anti-spam et anti-phishing** : Configurer des règles strictes pour filtrer les courriels indésirables et les tentatives de phishing.
- **Configuration correcte pour éviter les relais ouverts** : S'assurer que le serveur mail n'accepte pas les courriels destinés à des domaines extérieurs non autorisés.
- **Mise en place des protocoles d’authentification SPF, DKIM, DMARC** : Pour prévenir l'usurpation d'identité et assurer l'authenticité des emails envoyés.
- **Mise à jour régulière des logiciels et activation du TLS** : Pour sécuriser les communications entre serveurs et clients mail.

### 4.5 Prévoir les risques résiduels et organiser la réaction en cas d'incident (détection, réaction, et récupération)

- **Surveillance continue du serveur de messagerie** : Mise en place de journaux et d'alertes pour surveiller les activités suspectes.
- **Réponse rapide aux incidents** : Procédures pour désactiver rapidement les comptes compromis ou les services affectés.
- **Plan de récupération** : Sauvegarde régulière des données de messagerie et des configurations pour une restauration rapide en cas de problème.