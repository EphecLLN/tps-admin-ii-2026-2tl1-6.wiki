# Analyse de sécurité

**Groupe :** 2T l1-6
**Composition du groupe :** Decrème Matthieu, Junion Benjamin, Troch Stéfan
**Date :** 15/02/2026

### Déclaration d'usage de l'IA

J'ai utilisé mes connaissances, les pdfs théoriques du cours et  ChatGPT (comme outil) afin d'assimiler et de visualiser si j'étais dans le bon. La partie 3 fut un peu plus complexe. La partie 5 n'est peut etre pas assez complete mais coéherente pour un étudiant en BAC 2. 

<img width="693" height="540" alt="image" src="https://github.com/user-attachments/assets/97438c58-5fbb-4861-a06e-7ad880271894" />


Discussion n°1 : https://chatgpt.com/share/6a0827ff-9934-8326-89f7-a359329366fd


Discussion n°2 : https://chatgpt.com/share/6a086537-53c8-8326-9b2f-9158d4f3a3fd

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

<img width="1660" height="1021" alt="image" src="https://github.com/user-attachments/assets/2708a79c-74c2-43eb-b088-b0babec43ea7" /> 
<img width="945" height="1106" alt="image" src="https://github.com/user-attachments/assets/5b7adc66-4fb9-4347-a54e-d2be409d8cd5" />

J'ai réalisé le schéma via via Isoflow, un outil que j'ai trouvé sur google.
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
- **Actif 2 :** [Reverse Proxy / Point d'entrée principal, si il y'a une faille, cela pourrait compromettre l'intégrité du service Woodytoys]
- **Actif 3 :** [Infrastructure Docker (swarm) / Si compromis, faille et accès total possible aux services et codes sources]
- **Actif 4 :** [RabbitMQ / Interception des messages transmis ]
- **Actif 5 :** [Redis / système de cache ]
- **Actif 6 :** [Frontend / Interface publique. Si atteint, on peut détourner son utilisation et transmettre des informations/ données malveillantes ]
- **Actif 7 :** [OVH / Compromission physique pourrait compromettre l'intégralité du service ]
- **Actif 8 :** [Code source / Logique applicative + secrets (nom users et pwd) ]



- ...

### 3.2. Analyse de risques

*Pour chaque bien identifié, listez les vulnérabilités techniques et les menaces associées.  Evaluez ensuite le risque associé et proposez des contre-mesures adéquates.  Pour cela, complétez le tableau. N'hésitez pas à justifier vos choix en complément du tableau*.

| #   | Bien             | Vulnérabilité                      | Menace                  | Probabilité | Impact                                              | Estimation du risque | Contre-mesure                          |
| --- | ----------------- | ---------------------------------- | ----------------------- | ------------ | --------------------------------------------------- | -------------------- | -------------------------------------- |
| 1   | Base de données   | Défaillance du système de stockage | Perte de données        | Moyenne      | Fort                                                | Élevé                | Backup hors site                       |
| 2   | Base de données   | Entrées utilisateurs non validées | Injections SQL          | Moyen        | Faible (pas d'information critique dans la DB)      | Moyen                | Sécurisation des champs d’input        |
| 3   | Reverse Proxy     | Entrée publique aux services       | Intrusion malveillante  | Moyen        | Élevé                                               | Élevé                | Firewall + mises à jour                |
| 4   | RabbitMQ          | Interface admin ouverte            | Accès admin malveillant | Élevé        | Moyen                                               | Moyen                | VLAN IT + auth         spécifique      |
| 5   | Redis             | Aucun pwd                          | Accès à la cache        | Élevé        | Moyen                                               | Moyen                | VLAN IT + auth         spécifique      |                                        |
| 6   | Frontend          | Détourner son utilisation          | Accès aux données affi  | Moyen        | Moyen                                               | Moyen                | Sécuriser et build une image           | 
| 7   | OVH               | Accès physique aux serveurs        | Panne                   | Faible       | Moyen                                               | Moyen                | redondance + backup                    | 
| 8   | Code source       | Accès au code source               | Détourner utilisation   | Faible       | Moyen                                               | Moyen                | authentification                       |
| 9   | Reverse Prox      | Absence HTTPS                      | interception Traffic    | Élevé       | Elevé                                               | Elevé                | TLS/HTTPS                              |                                             
| 10   | Image Docker     | tag :latest                        | Instabilité des versions| Moyen       | Moyen                                               | Moyen                | Utiliser une version précise           |                             
| 11   | Infrastructure   | No Backup                          | perte des données      | Moyen       | Critique                                               | Elevé                | Sauvegardes programmées                 | 
| 12   | Reseau Overlay   | Services sur le meme reseau         | atteinte totale       | Eleve       | Eleve                                               | Elevé                | spliter les api/back/front              |
| 13   | Logs/monitoriring| Pas de systeme de logs centralisé   | Veille malveillante   | Eleve       | Eleve                                               | Elevé                | Mettre en place un monitoring           |
                                 
### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**
*Sur base de vos risques priorisés et en tenant compte d'un budget limité (PME), choisissez, parmi les contre-mesures, celles qu'il est raisonnable de mettre en place.  

> La plupart des mesures me semble réalisable avec un faible budget.
 - Mettre en place un systeme de logs
 - TLS /HTTPS
 - Ajout de pwd et d'authentification
 - Si on considère que mettre en place des backup est onéreux, au moins avoir une sauvegarde du code source. La redondance est chère.
 - Mise en place de reseaux distinct sur Docker

**Risques résiduels  :**
*Quels sont les risques qui ne seront pas couvert par des contre-mesures?  En quoi est-ce acceptable?

> Redondance, Si on a un back-up, ce n'est pas dramatique pour une pme (risque négligeable d'avoir des collateurs qui ne peuvent pas travailler quelques heures).
> Mise en place de firewalls.


---

## 4. Monitoring et maintenance

*Quels outils et processus seront utilisés pour surveiller l'infrastructure ? Comment être prévenus en cas de problème? Comment s'assurer que les contre-mesures sont toujours fonctionnelles ?*

> mettre en place un système de logs centralisés avec elastic search et kibana. Le tout sur un réseau a part et connecté a un NTC. Il est important de bien enregistrer les métriques  correctement ainsi que les traces. Il faut aussi définir des niveaux ( INFO, WARN, ERROR, FATAL)
> Pour s'assurer que le système de logs est toujours opérationnel et que les services aussi, on peut mettre en place une publication hebdomadaire des résultats et d'un envoi par mail de ceux-ci. On peut aussi prévoir un envoi de mail en cas de FATAL ou de ERROR.
## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

*Comment l'entreprise maintient-elle ses opérations en cas de perturbations ?*
C'est une bonne question. L'admin IT doit pouvoir fournir une solution temporaire le temps d'analyser les problèmes rencontrés.

### 5.2. Plan de Reprise après Sinistre (DRP)

*Comment restaurer l'application et les données après un incident majeur ?*
Il faut reset les serveurs et remettre en place la sauvegarde la plus récente et non corrompue.
>Il est important que l'administrateur réseau effectue des sauvegardes. (Idéalement chaque soir mais si pas chaque semaine, vu le budget serré).

- **Objectifs :**
  - **RTO (Recovery Time Objective) : *4H. Etant donné que nous sommes sur une PME. Il est possible que le temps de l'analyse + la remise en fonction puisse prendre une demi journée. Je suis tout seul dans le dpt IT et JUNIOR*
  - **RPO (Recovery Point Objective) : *24H. Le débat est grand au sein de l'entrprise. Idéalement nous pouvons perdre 24H. Mais dans les faits ici nous sommes entre 24h et 120h. Nous nous penchons sur une automatisation du back-up tout les jours. Il nous faut aussi contacter OVH car il est possible qu'ils nous fournissent un système comme celui-la.*
- **Stratégie de sauvegarde :** mettre en place un script qui automatise la sauvegarde. Ce script ne peut etre utlisé que via un user particulier.
- **Procédure de reprise :** 
>La première étape est de regarder les logs, d'essayer de suivre les traces et identifier les metriques ou la faille ou l'erreur a eu lieu.
 En cas d'erreur : 
- Analyser l'erreur, la comprendre et la corriger. 

En cas de faille, compromission: 
- Analyser les traces, les métriques et de-nouveau via les logs comprendre d'où vient l'erreur et jusqu'à quelle niveau elle s'est rependue.
- Ensuite corriger les credentials éventuellement corrompus et corriger la faille avant de remettre le service en route (en restaurant d'un back-up non corrompu sur lequel on applique les corrections nécessaires pour contrer ces failles.


Suite a mon échange avec ChatGPT je gagnerai a etre plus complet quant a certains points techniques mais la matiere semble comprise et en partie assimilée pour un "Junior" en Sécurité