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

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? 
- `172.17.0.2`
- `172.17.0.3`
2. Les containers peuvent-ils se joindre via ```ping``` ? 

<img width="1245" height="289" alt="image" src="https://github.com/user-attachments/assets/7813ef3c-95bc-4529-910d-b5d91f666388" />

3. Les containers ont-ils accès à Internet ? 

<img width="1723" height="307" alt="image" src="https://github.com/user-attachments/assets/8853dd10-12bf-4113-98f1-c75982d368fa" />

4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

| Aspect                     | Avantages du mode *bridge*                               | Inconvénients du mode *bridge*                           |
|---------------------------|-----------------------------------------------------------|-----------------------------------------------------------|
| Isolation                 | Bonne isolation du réseau hôte                            | Peut compliquer certains tests réseau                     |
| Gestion des ports         | Contrôle explicite via `-p` (évite conflits)              | Nécessite de mapper manuellement les ports                |
| Communication interne     | DNS Docker intégré (nom des conteneurs)                   | —                                                         |
| Sécurité                  | Moins d’exposition directe au réseau local                | —                                                         |
| Performances              | Overhead NAT faible mais existant                         | Pas optimal pour workloads réseau très intensifs          |
| Accessibilité réseau      | Parfait pour services internes ou dev                     | Pas visible directement sur le LAN sans port mapping      |
| Cas d’usage typiques      | Stacks multi-conteneurs, dev, services isolés             | Services devant apparaître comme des machines du réseau   |

### 2.2. Réseaux définis par l'utilisateur 

1. Création du réseaux 
Subnet crée : `172.18.0.0/16`
ip utilisés : `172.18.0.2/16`,`172.18.0.3/16`
Ping fonctionne

2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

| Critère                          | Bridge par défaut (`bridge`)                          | Bridge personnalisé (créé via `docker network create`)         |
|----------------------------------|--------------------------------------------------------|-----------------------------------------------------------------|
| Isolation                        | Isolation basique                                      | Isolation renforcée (réseau dédié)                             |
| DNS interne Docker               | Limité, pas de résolution automatique entre conteneurs | Résolution DNS automatique par nom de conteneur                |
| Communication entre conteneurs   | Possible mais moins pratique                           | Optimisée, pensée pour les stacks multi-conteneurs             |
| Contrôle de l’adressage IP       | Non (Docker choisit)                                   | Oui (tu peux définir subnet, gateway, IP range)                |
| Gestion des règles réseau        | Très limité                                            | Plus flexible (options de driver, IPAM, etc.)                  |
| Lisibilité / organisation        | Tous les conteneurs non configurés finissent dedans    | Réseau propre, dédié à une application ou un projet            |
| Sécurité                         | Plus exposé car partagé par défaut                     | Meilleure isolation entre projets                              |
| Cas d’usage typique              | Tests rapides, conteneurs isolés                       | Environnements structurés, docker-compose, microservices       |

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/71ed680f-7dea-4790-a326-ecd24c17e119" />

> On voit bien tous qui se crées


2. Documentez les commandes importantes. 

`docker compose up` =>récupere le .yaml qui est dans le dossier où on est et exe tout ça

`docker compose down` => down le compose en qui est up en ce moment où on est

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

<img width="1045" height="95" alt="image" src="https://github.com/user-attachments/assets/a0f3e626-2c03-4fa6-ba61-58e0f8376f60" />

<img width="997" height="90" alt="image" src="https://github.com/user-attachments/assets/75c7fbcc-c2da-4740-8cc7-482d03a5c758" />

<img width="1988" height="156" alt="image" src="https://github.com/user-attachments/assets/7afd2638-787e-4f79-a595-3c2f8c3cf031" />

<img width="899" height="225" alt="image" src="https://github.com/user-attachments/assets/80cf5c74-4eda-4d8a-b48d-0c9fb382d88f" />

<img width="910" height="224" alt="image" src="https://github.com/user-attachments/assets/bb331a33-89ba-4b63-8cbb-3374a81cd7c8" />

> On voit bien que le container A ne peut que communiquer avec le B et le C que avec le B aussi


### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 

