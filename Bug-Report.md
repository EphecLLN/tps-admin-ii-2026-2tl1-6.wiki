# Bug report ( Inventé ): Blog inaccessible

## Titre de l'issue & contexte :  
**Blog inaccessible :**
Le projet utilise une architecture Docker composée de trois services :

Nginx pour la gestion du trafic web

PHP-FPM pour le traitement applicatif

MariaDB pour la base de données

Depuis une récente mise à jour, un comportement inattendu est apparu :
- toutes les requêtes adressées au chemin https://blog.[Votre domaine] sont automatiquement renvoyées vers la page d’accueil du site (https://www.[Votre domaine]), ce qui rend le blog totalement inaccessible.

- Les conteneurs démarrent normalement, le site principal fonctionne sans problème, et aucun message d’erreur évident n’apparaît dans les logs.
Le dysfonctionnement semble lié à la manière dont les requêtes sont traitées, mais rien ne permet d’identifier immédiatement l’origine du problème.

---

## 1. Description du bug

Nom du groupe : **Seconde Session**  
Auteurs : **Decrème Matthieu, Troch Stefan, Junion Benjamin**

Le service *blog* de notre infrastructure web est inaccessible. Deux problèmes distincts mais liés ont été observés :

### Symptôme
  
- **Résultat attendu :**  
  Lorsqu’un utilisateur accède à l’URL :
https://blog.[Votre domaine] 
le serveur doit afficher la page d’accueil du blog, charger ses ressources propres et permettre la navigation

- **Résultat obtenu :**  
  Toute requête vers :
https://blog.[Votre domaine]  
est automatiquement renvoyée vers la page d’accueil du site principal (https://www.[Votre domaine]).
Aucun contenu du blog n’est affiché, et il est impossible d’accéder à une page interne du blog.
---

## 2. Description du système

### 🖧 Schéma réseau de l’infrastructure  

L’infrastructure repose sur deux réseaux Docker distincts :

- **dmz**  
  Contient les services `web` (Nginx) et `php`.  
  C’est le seul réseau exposé vers l’extérieur via Nginx.

- **db_net**  
  Contient les services `php` et `db` (MariaDB).  
  Réseau interne non exposé.

### Schéma logique

```
[Client HTTP/HTTPS]
        |
        v
   [Nginx - web]  <--->  [PHP-FPM - php]  <--->  [MariaDB - db]
         |                     |                     |
       dmz                  dmz + db_net           db_net
```

---

## Logiciels utilisés (avec leur version)

- **Nginx** : `nginx:1.26`  
- **PHP-FPM** : `php:8.3-fpm`  
- **MariaDB** : `mariadb:10.5`  
- **Docker Engine** : [version à compléter]  
- **Docker Compose** : [version à compléter]

## Configurations utilisées (pointeurs vers les fichiers)

- **docker-compose.yml**  
  → Racine du projet

- **Configuration Nginx**  
  → `./nginx.conf`  
  Monté dans le conteneur à : `/etc/nginx/nginx.conf`

- **Fichiers web**  
  - Site principal : `./www/` → `/var/www/html/www`  
  - Blog : `./www/` → `/var/www/html/blog`

- **Configuration PHP-FPM**  
  → Dockerfile dans `./php/`  
  (installation de `mysqli`)

- **Configuration MariaDB**  
  - Variables d’environnement : `root.env`, `db.env`  
  - Script d’initialisation : `./woodytoys.sql`  
  - Configuration DNS : `./my-resolv.cnf`  
  - Volume persistant : `dbdata:/var/lib/mysql`

- **Certificats SSL**  
  Montés depuis :  
  `[Chemin vers les certificats de votre domaine]` → `/etc/letsencrypt/live/[votre domaine]/`
---

## Instructions pour lancer l’infrastructure

1. **Cloner le repository :**

   ```
   git clone git clone --branch BugReport260420 --single-branch https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-6.git

   ```

2. **Entrer dans le dossier du projet :**
   ```
   cd tps-admin-ii-2026-2tl1-6
   ```

3. **Configurer les certificats SSL et les noms de domaine**

   Les étudiants doivent impérativement :

   - déposer leurs certificats Let’s Encrypt dans le dossier local prévu  
   - remplacer **tous les éléments entre crochets `[]`** dans :
     - `docker-compose.yml`
     - `nginx.conf`
   - ajouter dans leur DNS les entrées nécessaires pour que :
     - `xx-x.ephec-ti.be`
     - `www.xx-x.ephec-ti.be` 
     - `blog.xx-x.ephec-ti.be` 
     pointent vers **l’adresse IP du VPS** qui héberge l’infrastructure

   ### Exemple concret

   Supposons que :
   - le domaine soit : **xx-x.ephec-ti.be**
   - le sous-domaine web soit : **www.xx-x.ephec-ti.be**
   - les certificats soient stockés localement dans : `/home/etudiant/certs/`

   Alors, dans `docker-compose.yml`, la ligne suivante :

   ```
   - [Chemin vers les certificats de votre domaine]:/etc/letsencrypt/live/[votre domaine]/
   ```

   doit devenir :

   ```
   - /home/etudiant/certs:/etc/letsencrypt/live/xx-x.ephec-ti.be/
   ```

   Et dans `nginx.conf`, les lignes suivantes :

   ```
   ssl_certificate     /etc/letsencrypt/live/[votre domaine]/fullchain.pem;
   ssl_certificate_key /etc/letsencrypt/live/[votre domaine]/privkey.pem;

   server_name [nom DNS de votre machine qui host le web (blog)];
   return https://[nom DNS de votre machine qui host le web (www)]
   ```

   doivent devenir :

   ```
   ssl_certificate     /etc/letsencrypt/live/xx-x.ephec-ti.be/fullchain.pem;
   ssl_certificate_key /etc/letsencrypt/live/xx-x.ephec-ti.be/privkey.pem;

   server_name blog.xx-x.ephec-ti.be;
   return https://www.xx-x.ephec-ti.be;
   ```

   > **Important :**  
   > - Le domaine doit être identique partout.  
   > - Le chemin doit correspondre exactement à la structure demandé entre [].  
   > - Les entrées DNS doivent pointer vers l’IP du VPS, sinon Nginx ne pourra pas servir les certificats.

4. **Lancer l’infrastructure :**
   ```
   docker compose up -d
   ```

5. **Accéder au site :**
   - Site principal : `https://www.xx-x.ephec-ti.be`
   - Blog : `https://blog.xx-x.ephec-ti.be`

## 3. Etapes pour reproduire le bug

 - Allez sur le Site principal : `https://www.xx-x.ephec-ti.be`
 - Constatez que blog n'est pas accessible