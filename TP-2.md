# TP2 : Suite de la découverte de Docker

Noms des auteurs :  Matthieu Decreme - Ekss
Date de réalisation : 05-03-26

## 1. Les volumes Docker

Bind Mount : pour le partage de données avec l’hôte
Volume Docker : partage de données entre containers

Documentez les commandes importantes de cette section. 

> Pour lancer un mount "--mount" avec un dossier partagé avec l'hote
```
docker run  -p 80:80 
			--name web 
			--mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/
			custom-nginx

```

> Pour lancer un volume "--mount" avec la source du volume
```
docker run  -p 80:80
			--name web-volume
			--mount source=mon-volume-web,target=/usr/share/nginx/html/
			custom-nginx

```

> Commandes : 

`docker volume inspect mon-volume`
`docker volume create \<nom du container>`

> Les différences entre Docker Volume  et Bind Mount  

| Critère                     | Docker Volume                                      | Bind Mount                                           |
|-----------------------------|----------------------------------------------------|------------------------------------------------------|
| Localisation des données    | Géré par Docker dans `/var/lib/docker/...`         | Chemin exact du host défini par l’utilisateur        |
| Gestion                     | Docker crée, gère et optimise le stockage          | L’utilisateur gère manuellement le dossier du host   |
| Portabilité                 | Très portable entre environnements Docker          | Dépend du chemin exact du système hôte               |
| Sécurité                    | Plus isolé du système hôte                         | Accès direct au système de fichiers du host          |
| Performances                | Optimisé par Docker (souvent plus rapide)          | Peut être plus lent selon le FS du host              |
| Cas d’usage typiques        | Données persistantes d’apps (DB, configs internes) | Dév local, partage de code, besoin d’un chemin fixe  |
| Sauvegarde / migration      | Facile via `docker volume`                         | Dépend des outils du système hôte                    |

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 
2. Les containers peuvent-ils se joindre via ```ping``` ? 
3. Les containers ont-ils accès à Internet ? 
4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?
2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 
2. Documentez les commandes importantes. 

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 

