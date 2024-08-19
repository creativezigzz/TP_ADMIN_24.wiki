## **Problème de Certificat TLS sur notre VPS**

### **Introduction**

Lors de nos vacances, nous avons rencontré un dysfonctionnement lié à un certificat TLS expiré sur notre VPS. Ce certificat est essentiel pour sécuriser les communications via HTTPS pour le site web et pour le transfert sécurisé des e-mails.

### Identification des outils permettant la collecte des symptômes

1. Certbot
2. Wireshark

### Analyse des symptômes

Lorsque nous nous rendons sur notre site, nous pouvons voir que le navigateur nous indique que notre connexion n’est pas sécurisée, avec le code d’erreur : NET::ERR_CERT_DATE_INVALID.

![nav pas privé](https://github.com/user-attachments/assets/f66e887c-da93-4d89-b905-f71c45fe9473)

Nous pouvons également voir que lors de l’envoi d’un e-mail, une alerte nous indique que le certificat a expiré, empêchant l’envoi de l’e-mail.

<img width="859" alt="expiration certificat mail" src="https://github.com/user-attachments/assets/beb8b04b-7d14-4541-924e-ac11d9eb36dc">

<img width="859" alt="erreur envoi mail" src="https://github.com/user-attachments/assets/06854a8c-de6d-4380-8d14-72461cf67b1f">


Grâce à la commande `sudo certbot certificates` (dans le container), nous pouvons bien constater que le certificat a expiré.

![image](https://github.com/user-attachments/assets/d42b3079-0132-4071-8ac7-4b2b84fcf378)

Enfin, nous pouvons voir dans Wireshark, grâce au `filtre tls.handshake.type == 11`, que dans la trame au point “validity” le certificat est bien expiré.

<img width="1009" alt="expire wireshark" src="https://github.com/user-attachments/assets/8d792196-5ae8-414c-8f2a-6fb22db9f6c9">


### Identification du problème

Nous pouvons donc conclure que c’est le certificat TLS qui a expiré. Ce qui a rendu les sites (web et blog) via HTTPS indisponible ainsi que l’envoi de mail.

### Correction du problème

Grâce à la commande :

`certbot certonly --manual --preferred-chalenges=dns --email [thibaultdelime@gmail.com](mailto:thibaultdelime@gmail.com) --agree-tos -d *.l1-11.ephec-ti.be --force-renewal` 

Le certificat TLS est de nouveau valide, et le fonctionnement des services web et mail est rétabli. Nous pouvons voir que la nouvelle date est le 16/11/2024 (avant dernière ligne)
<img width="898" alt="Capture d’écran 2024-08-18 à 21 38 43" src="https://github.com/user-attachments/assets/5e43f25c-7d46-441c-a92c-8a791bc0a177">

Lorsque nous visitons le site web, le message d’erreur n’apparaît plus.

![Capture d’écran 2024-08-18 à 21 39 48](https://github.com/user-attachments/assets/d1994bf4-ce2c-4b70-81ef-4a1585fe7868)

Pour ce qui est du service mail, aucun message d’erreur n’apparaît et l’envoi des e-mails se réalise sans aucun souci.

Enfin, lorsque nous envoyons un e-mail ou nous nous connectons au site, dans Wireshark, nous constatons que lorsque le filtre `tls.handshake.type == 11` est appliqué, la date d'expiration est reporté.

<img width="1757" alt="Capture d’écran 2024-08-19 à 05 34 22" src="https://github.com/user-attachments/assets/4cf51b60-b0ff-48fc-8d8b-2da8352285d7">


### Conclusion

Grâce à l’analyse des symptômes via Certbot et Wireshark, nous avons pu identifier et résoudre l’expiration du certificat TLS et le prolonger jusqu’au 16/11/2024.