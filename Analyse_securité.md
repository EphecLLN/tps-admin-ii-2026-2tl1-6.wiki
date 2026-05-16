# Analyse de sécurité

**Groupe :** 2T l1-6
**Composition du groupe :** Decrème Matthieu, Junion Benjamin, Troch Stéfan
**Date :** 15/02/2026

### Déclaration d'usage de l'IA

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage).  Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

*Insérez ici votre schéma réseau clair et complet. Le schéma doit utiliser les conventions habituelles et identifier :*

<img width="1660" height="1021" alt="image" src="https://github.com/user-attachments/assets/2708a79c-74c2-43eb-b088-b0babec43ea7" /> 
<img width="945" height="1106" alt="image" src="https://github.com/user-attachments/assets/5b7adc66-4fb9-4347-a54e-d2be409d8cd5" />

### 1.2. Justification du schéma

> Le schéma tente a représenter les services mis en place pour l'entreprise Woodytoys. J'ai représenté une séparation entre le front / le back et les zones critiques tel que la DB. les load balancers sont representés mais ce sont des éléments logiques ( replicas, swarm gère lui meme la partie load balancer). 

### 2.3. Identification et description des flux

*Listez et décrivez tous les flux de données qui circulent dans l'architecture. Vous pouvez pour cela utiliser un tableau tel que celui ci-dessous.  
Une représentation des flux sous forme de flèches par dessus le schéma réseau est également nécessaire.*  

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

*Analysez ces flux sous l'angle de la sécurité.*

- Les flux sont tous nécéssaires : 
| Flux           | Justification      | 
| Flux           | Justification      |
| Flux           | Justification      |
| Flux           | Justification      || Flux           | Justification      |


- *Quels flux ont été bloqués ou restreints pour réduire la surface d'attaque (principe du moindre privilège) ?*
- *Comment assurez-vous l'intégrité et la confidentialité de ces flux ?*

---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

*Listez les actifs critiques de l'infrastructure WoodyToys (serveurs, bases de données, données utilisateurs, code source, etc.), et expliquez brièvement en quoi ils sont importants à protéger*

- **Actif 1 :** [Nom/Description]
- **Actif 2 :** [Nom/Description]
- ...

### 3.2. Analyse de risques

*Pour chaque bien identifié, listez les vulnérabilités techniques et les menaces associées.  Evaluez ensuite le risque associé et proposez des contre-mesures adéquates.  Pour cela, complétez le tableau. N'hésitez pas à justifier vos choix en complément du tableau*.

| #   | Bien            | Vulnérabilité                             | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
| --- | --------------- | ----------------------------------------- | ------------------------- | ----------- | ---------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| 1   | Base de données | Défaillance du système de stockage        | Perte de données          | Moyenne     | Fort                                           | Elevé                | Backup hors site                                              |
| 2   | Base de données | Entrées utilisateurs non validées         | Injections SQL            | Moyen       | Faible (pas d'information critique dans la DB) | Moyen                | Sécurisation des champs d'input                               |
| 3   | Serveur         | Accès non limité depuis le réseau interne | Intrusion dans le système | moyenne     | Fort                                           | Elevé                | Sécurisation des accès administrateur et ségrégation en VLANs |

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