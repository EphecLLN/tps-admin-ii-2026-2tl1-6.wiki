# # TP4 : Mise en place et sécurisation du DNS public
Noms des auteurs : 

* Matthieu Decreme : HE202579 - nom github : Ekss
* Benjamin Junion : HE202482 - nom Github : Boureym
* Stefan Troch : HE112419 - nom github : stefantroch(Erreur_504)

Date de réalisation : 02/03/2026

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```. 

-nom de domaine : ```l1-6.ephec-ti.be```
    

# 1.1 Préparation

## Organisation du VPS

### Hiérarchie des répertoires

Nous avons choisi l’organisation suivante sur le VPS :
 
```
~/TP4/bind/
├── conf/
│ └── named.conf
├── zones/
│ └── db.l1-6.ephec-ti.be
└── README.md
```
Cette structure permet de séparer :

- Les fichiers de configuration (`conf/`)
- Les fichiers de zone DNS (`zones/`)
- La documentation locale (`README.md`)

---

J'ai modifié le fichier /etc/resolv.conf du VPS afin de ne plus écouter sur le port 53.
Actuellement le fichier resolv.conf a 2 nameserver (8.8.8.8 et 1.1.1.1)

/ 
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container
j'ai créé un premier container DNS comme demandé.

<img width="1276" height="430" alt="image" src="https://github.com/user-attachments/assets/195d1957-c883-4e0b-b838-ddb2fa158d0e" />


Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

> la requête DIG effectuée (Screenshot au dessus) prouve que ce serveur n'est pas récursif. Il n'est pas configuré comme un résolveur. Ce comportement correspond a un serveur autoritaire.


### 1.2.2. Configuration du mode autoritaire 



- Interdiction de la récursion et de la mise en cache

> ```recursion no;``` ```allow-query-cache { none; };```

- Requêtes acceptées depuis tout l’Internet (nous souhaitons définir une zone publique)

> ```allow-query { any; };```

- Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser.

 ``` zone "l1-6.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-6.zone";
}; 
```



- Pourquoi interdit-on la récursion ? 
> Pas besoin d'envoyer les requetes sur internet. LE but n'est pas de faire un resolveur
> Il doit repondre uniquement pour sa ZONE
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  
> Non.


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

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

zone "11-6.ephec-ti.be." {
  type master;
  file "/etc/bind/db.l1-6.ephec-ti.be";
  allow-transfer {
    none;
  };
};

```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 



- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
Premiere étape : faire un ````named-checkzone l1-6.ephec-ti.be db.l1-6.ephec-ti.be```

ici petit screen qui montre que la zone est ok 👍 
<img width="871" height="54" alt="image" src="https://github.com/user-attachments/assets/4b433efc-c561-413f-9862-ecdfa33682aa" />

ensuite on monte le tout dans un container  avec cette commande : 


```
docker run -d --name dns -p 53:53/udp -p 53:53/tcp --mount type=bind,source=$(pwd)/conf/named.conf,target=/etc/bind/named.conf --mount type=bind,source=$(pwd)/zones/db.1l-6.ephec-ti.be,target=/etc/bind/db.1l-6.ephec-ti.be internetsystemsconsortium/bind9:9.18
```

Pour finir par un petit dig de la zone : 
<img width="765" height="444" alt="image" src="https://github.com/user-attachments/assets/4aeda4af-2bf2-491e-859c-aeded155b150" />


> Le dig ne fonctionne pas sur www.google.com, logique on est sur un SOA.

un petit ```netstat -nltpu``` permet de vérifer que nos ports sont bien en écoute

<img width="691" height="272" alt="image" src="https://github.com/user-attachments/assets/8f13b714-f604-4810-acf0-1fdab96b76fd" />

Et en IPV6 aussi 


- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
Il faut lancer l'application dans le container en avant plan. sinon il faut se connecter au container

```docker exec -t bin/sh``` et aller manuellement dans les logs. Pas pratique (container minimalise, il n'y a pas bash)

la solution via ```docker logs dns_soa``` viendra via la création du dockerfile

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

```
FROM internetsystemsconsortium/bind9:9.18

ADD /conf/named.conf /etc/bind/named.conf
ADD /zones/db.l1-6.ephec-ti.be /etc/bind/db.l1-6.ephec-ti.be
RUN chown -R bind:bind /etc/bind/


CMD [ "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
> j'ai retiré dans le CMD la commande permettant de lancer named.conf, car la config possède déjà un Entrypoint, du coup ça ne marchait pas.
ici comme nous lançons la commande via -g, donc en avant-plan, les logs sont dispo via ```docker logs dns_soa```

- Comment avez-vous validé votre image ? 
> simplement en la construisant. ```build -t dns_soa .``` Je n'ai rencontré aucuns pb
> Ensuite je l'ai rattachée a un container ```docker run -d --name dns_soa_l1-6 -p 53:53/tcp -p 53:53/udp dns_soa```
> et pour finir en faisant un ```ps -a ``` j'ai constaté que le container tournait correctement.
>les logs sont aussi disponibles

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

```
l1-6.ephec-ti.be.      IN NS   ns1.l1-6.ephec-ti.be.
l1-6.ephec-ti.be.      IN NS   ns2.l1-6.ephec-ti.be.

ns1.l1-6.ephec-ti.be.  IN A    91.134.137.7
ns2.l1-6.ephec-ti.be.  IN A   91.134.138.142
```
Ici nous avons un ns primaire et un ns secondaire

- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC
> Modificiation de la conf named.conf 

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

zone "l1-6.ephec-ti.be." {
  type master;
  file "/etc/bind/db.l1-6.ephec-ti.be";
  allow-transfer {
    none;
  };

//DNSSEC
  inline-signing yes;
  dnssec-policy default;

};

```
## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 

```
;; ANSWER SECTION:
l1-6.ephec-ti.be.       3600    IN      DNSKEY  257 3 13 cvzXJ3GiS60NCH6Zo1VkSsYCRfQIaNwyI+geO3uL8EJTcyNQDnMEXx89 8dtSZFSc8Rj1Q2jYsjwcpgyk9AA6Kg==

```

```
l1-6.ephec-ti.be.       3600    IN      SOA     ns1.l1-6.ephec-ti.be. admin.l1-6.ephec-ti.be. 2026030412 3600 900 604800 3600
l1-6.ephec-ti.be.       3600    IN      RRSIG   SOA 13 3 3600 20260323160315 20260309150315 55261 l1-6.ephec-ti.be. UsEZVFp7EmtbXeJNS1lRZH05yMTm6nj88hsnyeafj3YI1Q0PvENoXU84 hwWKMjVRU6SkkXVBLfEFiZqkPdicOA==
```

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

<img width="758" height="874" alt="image" src="https://github.com/user-attachments/assets/4facd2b1-aab4-4be7-8360-763ad888b57e" />



 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

```
/etc/bind # dnssec-dsfromkey /var/cache/bind/Kl1-6.ephec-ti.be*.key
l1-6.ephec-ti.be. IN DS 55261 13 2 F61C3FCAF475256E6D787C30520E8FBCEF58B2E0CF2E809B7522039A27978E53
```

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




