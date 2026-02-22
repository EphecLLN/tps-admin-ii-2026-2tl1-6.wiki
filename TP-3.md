# TP3 : Sécurisation des VPS

Noms des auteurs : 

* Matthieu Decreme : HE202579
* Benjamin Junion : HE202482
* Stefan Troch : HE112419

Date de réalisation : 22-02-26
 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [X] Mettre à jour le système d'exploitation.
> `sudo apt update` et `sudo apt upgrade`
- [X] Modifier le port d'écoute SSH par défaut.

> `sudo nano /etc/ssh/sshd_config` j'ai donc mit un port connu et activé en retirant le '#'

> et j'ai redémarré mon VPS

> J'ai vérifié que le port 22 ne marche plus et c'est le cas mon nouveau port est activé

> `ssh -p <numéro_de_port> <utilisateur>@<adresse_ip>`

- [X] Créer un utilisateur avec des droits restreints
> J'ai crée un nouvel user 'ekss' qui appartient aux groups ekss users et docker

> Et ce user peut se connecter en ssh
 
- [X] Désactiver l'accès SSH de l'utilisateur ```root```
> `sudo nano /etc/ssh/sshd_config` j'ai donc changer le "#PermitRootLogin prohibit-password" en "PermitRootLogin no"

>  Et pour plus de sécurité j'ai désactiver le mot de passe root `"sudo passwd -l root"`
- [X] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

> Règle : ([RTFM](https://help.ubuntu.com/community/UFW))
> * allow 53/tcp
> * allow 53/udp
> * allow 'port ssh'

> J'ai aussi désactivé le LLmNR car c'est pas utile pour le moment (`sudo nano /etc/systemd/resolved.conf`)

- [X] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
```
[DEFAULT]
bantime = 30m
findtime = 10m
maxretry = 3
backend = systemd

[sshd]
enabled = true
port = "mon port ssh"
filter = sshd
```


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
- [X] Création des clées dans le dossier .ssh du $home local
> ssh-keygen -t ed25519 -a 100
> 
```
Your identification has been saved in VpsDeFou

Your public key has been saved in VpsDeFou.pub

The key fingerprint is:
SHA256:********************************* ____@____

The key's randomart image is:
+--[ED25519 256]--+
|                 |
|                 |
|                 |
|                 |
|                 |
|                 |
|                 |
|                 |
|                 |
+----[SHA256]-----+
```

> Copie de la clé publique pour permettre la connexion sur les users qu'on souhaite

```
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
```

- [X] Désactiver la connexion par mdp 
> Les modifications a faire (sshd_config.d/50-cloud-init.conf a priorité donc faut bien le modifier)

> /etc/ssh/ssh_config:   PasswordAuthentication no

> /etc/ssh/sshd_config.d/50-cloud-init.conf : PasswordAuthentication no

## 3.  Prise en main du VPS

> J'ai crée un Dockerfile ensuite une image et ensuite un container 
> Et victoire on peut y accédé 

![Description du gif](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExZzloYzk4M3I3MnpsOHhic2x2ZGdwOHhvajF6ZHp6dWswNXo5NjEzYyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/blSTtZehjAZ8I/giphy.gif)

