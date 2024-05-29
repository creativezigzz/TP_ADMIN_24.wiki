# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

**Nom de domaine : l1-11.ephec-ti.be**

## 1.2 Mise en place du serveur autoritaire

### 1.2.2 Configuration du mode autoritaire

Voici le fichier `named.conf` qui nous a été donné dans le TP :

```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-11.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-11.ephec-ti.be.zone";
  allow-transfer {
    none;
  };
  inline-signing yes;
  dnssec-policy default;
};
```

Ce fichier `named.conf` permet de :
* N'utiliser ni la récursion, ni la mise en cache
* Réaliser des requêtes depuis tout l'Internet
* Est définis en tant que maître de la zone grâce à la spécification du fichier de zone à utiliser que voici :

Fichier de zone `l1-11.ephec-ti.be.zone` :
```
$TTL    86400
@               IN      SOA     ns.l1-11.ephec-ti.be. admin.l1-11.ephec-ti.be. (
                                2023041701      ; serial number
                                14400              ; refresh
                                3600            ; retry
                                604800          ; expire
                                86400           ; minimum TTL
                                )
                	IN      NS      ns.l1-11.ephec-ti.be.
                   	IN      A       54.37.14.39
ns			IN      A       54.37.14.39
www			IN	A	54.37.14.39
```

Questions : 
* Pourquoi interdit-on la récursion ?  
La récursion est désactivée pour empêcher que notre serveur DNS soit utilisé dans des attaques DDoS.  

* Devez-vous configurer une zone inverse pour votre sous-domaine ? Pourquoi ?
Non, car il n'est pas nécessaire de réaliser une résolution inverse pour services que nous avons.

Nous pouvons confirmer que l'implémentation a été réalisée avec succès, car la commande dig renvoie une réponse cohérente.
![Capture d’écran 2024-05-29 à 18 33 47](https://github.com/creativezigzz/TP_ADMIN_24/assets/73597301/fea95fc1-ae4c-4474-8651-744352060887)


### 1.2.3 Construction d'une image pour votre serveur autoritaire

Voici l'image de notre serveur autoritaire sous forme d'un fichier `Dockerfile`.

```Dockerfile
FROM internetsystemsconsortium/bind9:9.18

COPY ./data/named.conf /etc/bind/named.conf
COPY ./data/l1-11.ephec-ti.be.zone /etc/bind/l1-11.ephec-ti.be.zone

RUN chown -R bind:bind /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

### docker-compose.yaml

Nous passons directement par un docker-compose afin de tout réunir dans un seul et même fichier.

```docker-compose.yaml
services:
  dns:
    build: ./bind
    container_name: dns
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
networks:
  dmz:
    name: dmz
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
          gateway: 10.0.0.1
```

## 1.3 Délégation de la zone


**Ressources Record** 
Comme mentionné dans le fichier de zone, nos RR envoyé à la zone parente sont :

```
l1-11.ephec-ti.be.	IN      NS      ns.l1-11.ephec-ti.be.
ns.l1-11.ephec-ti.be.	IN      A       54.37.14.39 
```


# 2. Sécurisation DNSSEC

## 2.1 Génération des clés et signature de la zone

Une fois que les deux lignes (voir ci-dessous) sont ajoutées et le serveur DNS redémarré, les clés devraient être dans le dossier `/var/cache/bind`. 
```
 inline-signing yes;
 dnssec-policy default;
```
## 2.2 Validation de la clé publique via la zone parente

Le RR DS de la clé DNSSEC publique s'obtient grâce à la commande :  
`dnssec-dsfromkey -f Kl1-11.ephec-ti.be.+013+63429.key l1-11.ephec-ti.be`

Ce qui nous renvoi ceci :  
`l1-11.ephec-ti.be. IN DS 63429 13 2 6043F94B84A05D2791525D79AD76E817F8E38A7BC7B44353F668432F0C3AA1F0`

## 2.3 Tester la sécurisation d'une zone DNS

Nous pouvons tester avec que tout fonctionne avec `dig @1.1.1.1 +dnssec www.l1-11.ephec-ti.be`

```
dig @1.1.1.1 +dnssec www.l1-11.ephec-ti.be

; <<>> DiG 9.11.5-P4-5.1+deb10u10-Debian <<>> @1.1.1.1 +dnssec www.l1-11.ephec-ti.be
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51448
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232
; OPT=15: 00 0a 66 6f 72 20 44 4e 53 4b 45 59 20 62 65 2e 2c 20 69 64 20 3d 20 31 32 36 36 34 ("..for DNSKEY be., id = 12664")
;; QUESTION SECTION:
;www.l1-11.ephec-ti.be.		IN	A

;; ANSWER SECTION:
www.l1-11.ephec-ti.be.	86400	IN	A	54.37.14.39
www.l1-11.ephec-ti.be.	86400	IN	RRSIG	A 13 4 86400 20240420021659 20240407145756 43527 l1-11.ephec-ti.be. xeYsKlqNqr77o92STRMhCxj5IVzdG54DrROQ4EgRs//Y9LXwl9G38yL8 0zNDhwHyOYRa1AQfN3WJWgpwgly4HA==

;; Query time: 46 msec
;; SERVER: 1.1.1.1#53(1.1.1.1)
;; WHEN: Sun Apr 07 16:01:43 UTC 2024
;; MSG SIZE  rcvd: 211
```

Et aussi la commande `delv`
```
delv l1-11.ephec-ti.be
;; validating l1-11.ephec-ti.be/A: no valid signature found
; unsigned answer
l1-11.ephec-ti.be.	86400	IN	A	54.37.14.39
l1-11.ephec-ti.be.	3200171710 IN	RRSIG	A 13 3 86400 20240420021659 20240407145756 43527 l1-11.ephec-ti.be. UufIdsUlPd3oK4oC9v2GD5cZth5fRY6jtrt1M7NspXT/96OEB7jCSKF5 Q8UDX9sOD3b5ZWrWCL7JlbhQiIdQlQ==
```

L'erreur ligne 1 et 2 est à cause du fait que nous n'avons pas transmis le record à la zone parente `ephec-ti.be`.
