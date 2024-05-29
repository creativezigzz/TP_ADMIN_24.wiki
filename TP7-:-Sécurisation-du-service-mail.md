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

