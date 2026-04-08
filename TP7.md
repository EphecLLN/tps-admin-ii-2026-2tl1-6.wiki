# TP7 : Sécurisation du service mail

Noms des auteurs :  Troch Stéfan & Decreme Matthieu & Junion Benjamin
Date de réalisation : 28/03/2026

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  
> voici les renseignements MX et un RR de type A pour le mail. (j'ai configuré 2 serveurs)


```
;MX Records

@       IN      MX      10      mail.l1-6.ephec-ti.be
@       IN      MX      20      mail2.l1-6.ephec-ti.be
mail            IN      A        91.134.137.7
mail2           IN      A       91.134.138.142

```
- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 

```
petit-poney@vps-09995f3d:~/bind$ dig MX l1-6.ephec-ti.be

; <<>> DiG 9.18.44-1~deb12u1-Debian <<>> MX l1-6.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 59612
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; EDE: 23 (Network Error)
;; QUESTION SECTION:
;l1-6.ephec-ti.be.              IN      MX

;; ANSWER SECTION:
l1-6.ephec-ti.be.       3600    IN      MX      10 mail.l1-6.ephec-ti.be.
l1-6.ephec-ti.be.       3600    IN      MX      20 mail2.l1-6.ephec-ti.be.

;; Query time: 2032 msec
;; SERVER: 1.1.1.1#53(1.1.1.1) (UDP)
;; WHEN: Sat Mar 28 14:04:42 UTC 2026
;; MSG SIZE  rcvd: 94
/bind$ dig A mail.l1-6.ephec-ti.be

; <<>> DiG 9.18.44-1~deb12u1-Debian <<>> A mail.l1-6.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 7618
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; EDE: 23 (Network Error)
;; QUESTION SECTION:
;mail.l1-6.ephec-ti.be.         IN      A

;; ANSWER SECTION:
mail.l1-6.ephec-ti.be.  3600    IN      A       91.134.137.7

;; Query time: 2028 msec
;; SERVER: 1.1.1.1#53(1.1.1.1) (UDP)
;; WHEN: Sat Mar 28 14:05:15 UTC 2026

```


> ceci cetait pour la partie DNS


> pour la partie mail:
> L'idée est d'utiliser l'image docker toute prête pour le service mail. J'ai donc téléchargé ces 2 fichiers via la commande suivante : 

 ```DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"
 ```

```compose.yaml```     Comment lancer le container
```mailserver.env```    parametres de config du serveur mail.

> j'ai suivi le tp et modifié 

dans mailserver : SSL_TYPE à la valeur **letsencrypt**
dans compose.yaml :  indiquez le FQDN correspondant à votre MX
hostname: **mail.l1-6.ephec-ti.be**

> j'ai ensuite suivi le tp et créé le containair mail et créé 2 users.

mes tests montrent que le service mail fonctionne en interne. pas vers lexterieur.
- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

<img width="1430" height="380" alt="image" src="https://github.com/user-attachments/assets/9d1b0d3e-bc28-495a-af8c-f0c2766e26a0" />
<img width="1417" height="916" alt="image" src="https://github.com/user-attachments/assets/637e7ca0-299f-44a6-89ef-d378dda2c541" />


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
> Sous forme de fichier texte

```
petit-poney@ctl:~/mail/docker-data/dms/config$ cat postfix-accounts.cf
admin@l1-6.ephec-ti.be|{SHA512-CRYPT}$6$3b5/yBmwMTUPTzPc$scV.N5PkkeDcoKdNNEO7Zx8TeHqbQuOjLDuWGNIgY5SXyseSg1drGEX82dqHQ3/yltZzmiDyh6qVNba7O5O9p1
stefan@l1-6.ephec-ti.be|{SHA512-CRYPT}$6$/fThERvDV20jCaDV$DAJfjUjnDEHj02qaEW6u/52Eeu6p9r3ctHSQAH/snsfp2v2cGD5vAG8BjwoLS/s.iow8C5wSrtZh3Wv/XB3oZ0
petit-poney@ctl:~/mail/docker-data/dms/config$

```
2. Quel est le format de mailbox utilisé?  

> **Maildir** un fichier par mail. Rapide, Moins de problèmes si un mail est corrompu.
```
./docker-data/dms/mail-data/
└── l1-6.ephec-ti.be/
    └── user/
        ├── cur/   ← mails lus
        ├── new/   ← mails non lus
        └── tmp/   ← mails en cours de traitement

```

# 2. Sécurisation du service mail





## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail
> Selon la config ils le font tous.
```       - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
      - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
      - "465:465"  # ESMTP (implicit TLS)
      - "587:587"  # ESMTP (explicit TLS => STARTTLS)
      - "993:993"  # IMAP4 (implicit TLS)
```
> La difference se fait entre implicit et explicit. Explicit ne chiffre pas dés le départ. STARTTLLS fait une phase initiale en clair.


- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

<img width="1417" height="560" alt="image" src="https://github.com/user-attachments/assets/c18d7e02-6c16-4a06-8ac7-fa695c65dd57" />
> on constate le 3way handshake. Thunderbird chiffre entierement l'échange. (port 465)


### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

3 étapes : DMARC,DKIM,SPF

> SPF : Sender policy framework : List authorized IP addresses and domains that can send email on behalf of your domain. 
> RR DNS : 

```;spf
l1-6.ephec-ti.be        IN      TXT     "v=spf1 ip4:91.134.137.7 -all"```


> DKIM : Ensure email authenticity by cryptographically signing emails.

```root@mail:/# setup config dkim
2026-03-31 08:48:19+00:00 INFO  open-dkim: Creating DKIM private key '/tmp/docker-mailserver/opendkim/keys/l1-6.ephec-ti.be/mail.private'
```
> cette clé est ensuite ajoutée dans le fichier de zone du DNS

> DMARC


### 2.2.1. L'alignement des records MX-PTR-A 
<img width="908" height="654" alt="image" src="https://github.com/user-attachments/assets/714f710f-dd3d-4e69-8635-55cd80a5d7be" />

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape. 
<img width="1169" height="267" alt="image" src="https://github.com/user-attachments/assets/1ae3c7fe-1507-443e-b66e-be448fc1b3bc" />


 
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 


- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
> j'ai suivi un tuto pour configurer DMARC voici le RR que j'ai rajouté dans le DNS:

```
_dmarc.l1-6.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:admin@l1-6.ephec-ti.be;"
```
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  
<img width="264" height="258" alt="image" src="https://github.com/user-attachments/assets/5b1ee31e-79f8-4cd4-b453-b424b1dc3c16" />
Nous sommes sur le plus bas level selon SuperTool de MxToolbox et dmarcguide
<img width="1075" height="53" alt="image" src="https://github.com/user-attachments/assets/43d12ee5-69ec-4c38-acb8-63fbf4344ddf" />
Nous allons implémenter  quelques sécurités : rajouter une politique DMARC p=none devient p=reject.et on rajoute pct =100 pour avoir un BIMI
<img width="853" height="503" alt="image" src="https://github.com/user-attachments/assets/4760f6e4-1273-47f9-989c-d0e282198ff5" />

<img width="177" height="167" alt="image" src="https://github.com/user-attachments/assets/6b3de47a-65b3-4ea9-a60d-698c9cd2ab16" />

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  dockdocke
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  