# Mise en place du service mail

## 1.1 Configuration au niveau du DNS

Ajout du RR :           `               IN	MX  10  mail.l1-11.ephec-ti.be.`  
Ainsi que le record A : `mail		IN	A	54.37.14.39`  
Et nous avons envoyé notre Record PTR à Mme Van Den Schrieck : `mail.l1-11.ephec-ti.be.`

## Récupération des fichiers du serveur mail

Nous avons récupéré les fichiers pour le container mail en utilisant ces commandes : 
```
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
```

Nous avons grâce à cette commande 2 fichiers :
- `compose.yml` où nous avons ajouté notre FQDN `mail.l1-11.ephec-ti.be`
- `mailserver.env` où nous avons modifié la variable ainsi que ça valeur : `SSL_TYPE=letsencrypt`

## 1.3 Certificats TLS

Nous avons ajouté dans le `docker-compose.yml` :
`      - ./nginx/letsencrypt:/etc/letsencrypt`

Qui permet de créer le volume en mettant les certificats à disposition du container mail.

## 1.4 Démarrage et test du serveur

Nous pouvons constater que le serveur fonctionne correctement  
![Capture d’écran 2024-05-30 à 04 54 10](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/b8a879f2-620d-4099-ae1e-51b2aef2b4ac)

![Capture d’écran 2024-05-30 à 04 53 03](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/8f4ceac6-9038-4987-b998-0fd084f05b5f)

# 2 Sécurisation du service mail

## 2.2 Authentification du domaine

### 2.2.1
Nous avons ajouté l'enregistrement MX :  
`		IN	MX  10  mail.l1-11.ephec-ti.be.`  
Un enregistrement A :  
`mail		IN	A	54.37.14.39`  

(Configuration réalisé au point 1.1)  
Nous pouvons constater que la mise en place a été correctement.

### 2.2.2 SPF

Dans notre fichier de zone, nous avons ajouté cette ligne :
`                IN      TXT     "v=spf1 mx -all"`

Cette ligne indique que le domaine l1-11.ephec-ti.be enverra des emails depuis son MX et que toutes les autres IP doivent être rejetées (-all).

### 2.2.3 DKIM

DKIM est une cryptographie asymétrique pour vérifier la signature d’un mail, on va donc faire appel à la clé publique correspondante à la clé privée utilisée pour la signature.  

La mise en place de DKIM se fait également dans le fichier de zone

```
mail._domainkey.l1-11.ephec-ti.be.	IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAwSnv/NECPqpvzXly0F2xz1Iu01UWSOPNvKIdcu6mERBBkJfM/iERs05qKgnxXssREWNvqhlVfaaRo1wVxmucLc/qAsDeCGNK9PbGlYl7D098DD2iv98v0Yp13HYbBhVBYfiRg3jkeUz5aD1I2YsaWSDslZCDIPgi4+6X2kn4ZvffGsRqbMSH6yHLgzfz8gSljBKJxQ71XdIMUK"
	  "IxcxrySBE9omqNZvKeTOhKk1I09Sj/ViU0OSDrMtys7FZsKzNVYHw83brxXGDetOF4sjQRpbysJnuLFFtDTaOwaCtvCskEESRX8xC7I7PzEpm5IT6PwVTWd5vZHMiTPOzekKgbQQIDAQAB" )  ; ----- DKIM key mail for l1-11.ephec-ti.be
```

### 2.2.4 DMARC

Pour finir DMARC qui permet d’annoncer aux autres serveurs mail ce qu’il faut faire en cas de réception de mail “douteux”
```
_dmarc.l1-11.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; rua=mailto:igzz@l1-11.ephec-ti.be; ruf=mailto:igzz@l1-11.ephec-ti.be; sp=quarantine; ri=86400"
```

## 2.3 Filtrage du spam
Nous avons activé le spamassasin à 1 dans le fichier mailserver.env

Nous pouvons constater que les mails sont bien déplacé en spam.

![Capture d’écran 2024-05-30 à 05 24 29](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/bd88ea35-a3cb-49e7-bcde-84145c5c901c)
![Capture d’écran 2024-05-30 à 05 24 32](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/073b949d-2c85-4ea0-80cc-c5912f02e169)

![Capture d’écran 2024-05-30 à 05 20 32](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/2c7b49ee-d26b-4a20-9a72-61133094558b)

