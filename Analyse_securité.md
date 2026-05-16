# Analyse de sécurité

**Groupe :** 2T l1-6
**Composition du groupe :** Decrème Matthieu, Junion Benjamin, Troch Stéfan
**Date :** 15/02/2026

### Déclaration d'usage de l'IA

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage).  Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

<img width="1660" height="1021" alt="image" src="https://github.com/user-attachments/assets/2708a79c-74c2-43eb-b088-b0babec43ea7" /> 
<img width="945" height="1106" alt="image" src="https://github.com/user-attachments/assets/5b7adc66-4fb9-4347-a54e-d2be409d8cd5" />

### 1.2. Justification du schéma

> Le schéma tente a représenter les services mis en place pour l'entreprise Woodytoys. J'ai représenté une séparation entre le front / le back et les zones critiques tel que la DB. les load balancers sont representés mais ce sont des éléments logiques ( replicas, swarm gère lui meme la partie load balancer). 

### 2.3. Identification et description des flux

| Source           | Destination          | Protocole | Port     | Sens            | Justification            |
| :--------------- | :------------------- | :-------- | :------- | :-------------- | :----------------------- |
| Utilisateur      | Reverse Proxy        | HTTP/TCP  | 125/tcp  | Entrant         | Accès utilisateur public |
| Reverse Proxy    | Front                | HTTP/TCP  | 80/tcp   | Entrant/Sortant | Routage vers interf web  |
|  Reverse Proxy   | API Misc             | HTTP/TCP  | 5000/tcp | Entrant/Sortant | Routage API              |
|  Reverse Proxy   | Orders Service       | HTTP/TCP  | 5000/tcp | Entrant/Sortant | Routage Commades         |
|  Reverse Proxy   | Product Service      | HTTP/TCP  | 5000/tcp | Entrant/Sortant | Routage produits         |
| Orders Service   | MariaDB              |MySQL/TCP  | 3306/tcp | Entrant/Sortant | lecture & ecriture DB    |
| Product Service  | MariaDB              |MySQL/TCP  | 3306/tcp | Entrant/Sortant | lecture & ecriture DB    |
| Product Service  | REDIS                |REDIS/TCP  | 6379/tcp | Entrant/Sortant | Mise en cache données    |
| Orders Service   | RabbitMq             | AMQP/TCP  | 5672/tcp | Entrant/Sortant | Messages Asynchrones     |
| WORKER           | RabbitMq             | AMQP/TCP  | 5672/tcp | Entrant/Sortant | Consommation des messages|
|DNS DOCKER        |DNS DOCKER            |DNS        | 53/UDP   | Entrant/Sortant | Résol noms conteneurs    |

La résolution se fait via le DNS interne de docker (les noms des containeurs sont repris. J'ai trouvé intéressant de l'indiquer dans la gestion des flux.


### 2.4. Analyse  des Flux



- Les flux sont nécessaires : 

| Flux                   | Justification       |
| :--------------------- | :---------------------------------------- |
| User     → Reverse     | Accès public aux différents services      | 
| Reverse  → Front       | Afficher/Rendre accessible interface web  |
| Reverse  → API         | Traiter req API                           |
| Reverse  → Orders      | Traiter req orders                        |
| Reverse  → Products    | Traiter req Products                      |
| API      → MariaDB     | lecture & écriture DB                     |
| Products → REDIS       | Utilisation de la cache                   |
| Orders   → RabbitMq    | Communication asyncrhone                  |
| Workers  → RabbitMq    | Consommation des messages                 |
| R-P      → DNS interne | Consommation des messages                 |


- Flux restreints ou bloqués pour réduire la surface d’attaque

| Mesure                    | Description                              | Objectif                                                |
| :------------------------ | :--------------------------------------  | :------------------------------------------------------ |
| Reverse proxy             | Une entrée publique                      | Evite une exposition du backend                         |
| API internes séparées     | Chaque API a son propre container        | Réduit le risque de propagation d'infiltration          |
| DB non exposée            | Port de la db non exposée                | protection des données de la DB                         |
| REDIS non exposé          | Port de la Redis non exposé              | Protection de la cache et des accès possibles au donnée |
| RABBITMQ non exposé       | Port de RabbitMQ non exposé              | protection du boker et des messages diffusés            |
| Rate limit Reverse Proxy  | `Limit_req` reduit les req possibles     | Protection brute-force & déni service                   |
| Burst limit Reverse Proxy | `burst=5` autorise des pics de req       | Contrôle sur les rafales de requetes autorisées         |


- Intégrité et confidentialité des flux
| Mesure                                 | Description                                            | 
| :------------------------------------- | :----------------------------------------------------  |
| Utilisation d'un Reverse Proxy         | Point d'entrée unique, filtrage des entrées            |
| Conteneurisation des services          | Chaque service Back + DB est isolé et port non publié  |
| DNS interne                            | Swarm utilise le DNS interne                           |
| Microservices                          | Découpage des services en micro services               |
| HTTP status 429                        | On bloque les users dépassant les bornes !             |

 
On notera tout de même l'absence du protocole HTTPS, pas de filtrage "réel" et qu'a ce stade, si  un container est compromis, il pourrait y  avoir un accès a l'ensemble de ceux-ci. Un point d'amélioration facile serait de créer plusieurs réseaux distinct.


---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

*Listez les actifs critiques de l'infrastructure WoodyToys (serveurs, bases de données, données utilisateurs, code source, etc.), et expliquez brièvement en quoi ils sont importants à protéger*

- **Actif 1 :** [Base de donnée / Contient tout les informations produits, commandes]
- **Actif 2 :** [API's/ Code source a proteger]
- **Actif 3 :** [serveurs / Infrastructure de l'entreprise]
- **Actif 4 :** [Frontend / Interface grapique]
- **Actif 5 :** [Local serveur / locaux serveur chez OVH]

- ...

### 3.2. Analyse de risques

*Pour chaque bien identifié, listez les vulnérabilités techniques et les menaces associées.  Evaluez ensuite le risque associé et proposez des contre-mesures adéquates.  Pour cela, complétez le tableau. N'hésitez pas à justifier vos choix en complément du tableau*.

| #   | Bien            | Vulnérabilité                             | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
| --- | --------------- | ----------------------------------------- | ------------------------- | ----------- | ---------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| 1   | Base de données | Défaillance du système de stockage        | Perte de données          | Moyenne     | Fort                                           | Elevé                | Backup hors site                                              |
| 2   | Base de données | Entrées utilisateurs non validées         | Injections SQL            | Moyen       | Faible (pas d'information critique dans la DB) | Moyen                | Sécurisation des champs d'input                               |
| 3   | Serveur         | Accès non limité depuis le réseau interne | Intrusion dans le système | moyenne     | Fort                                           | Elevé                | Sécurisation des accès administrateur et ségrégation en VLANs |
| #   | local Serveu    | Intrusion dans les locaux                 | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**
*Sur base de vos risques priorisés et en tenant compte d'un budget limité (PME), choisissez, parmi les contre-mesures, celles qu'il est raisonnable de mettre en place.  

**Risques résiduels  :**
*Quels sont les risques qui ne seront pas couvert par des contre-mesures?  En quoi est-ce acceptable?

---

## 4. Monitoring et maintenance

*Quels outils et processus seront utilisés pour surveiller l'infrastructure ? Comment être prévenus en cas de problème? Comment s'assurer que les contre-mesures sont toujours fonctionnelles ?*

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

*Comment l'entreprise maintient-elle ses opérations en cas de perturbations ?*

### 5.2. Plan de Reprise après Sinistre (DRP)

*Comment restaurer l'application et les données après un incident majeur ?*

- **Objectifs :**
  - **RTO (Recovery Time Objective) : *valeur + justification*
  - **RPO (Recovery Point Objective) : *valeur + justification*
- **Stratégie de sauvegarde :**
- **Procédure de reprise :** *Décrivez ce que vous feriez concrètement si l'application utilisée dans les TPs est victime d'une attaque.  Comment rétablir le service?*  