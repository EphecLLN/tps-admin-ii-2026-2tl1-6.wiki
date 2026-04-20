# Bug report : Blog inaccessible 🥹

## Titre de l'issue  
**Blog inaccessible : mauvais chemin dans `docker-compose.yml` et mauvaise redirection dans `nginx.conf`**

---

## 1. Description du bug

Nom du groupe : **Seconde Session**  
Auteurs : **Decrème Matthieu, Troch Stefan, Junion Benjamin**

Le service *blog* de notre infrastructure web est inaccessible. Deux problèmes distincts mais liés ont été observés :

### 🔍 Symptôme 1 — Le conteneur *blog* ne sert pas les bons fichiers  
- **Résultat attendu :**  
  Le service `blog` doit servir les fichiers du répertoire prévu pour le blog.

- **Résultat obtenu :**  
  Le volume monté dans le conteneur pointe vers un répertoire incorrect, ce qui empêche le blog d’être servi correctement.

mettre screebshot

---

### 🔍 Symptôme 2 — Le reverse proxy Nginx redirige `/blog` vers la page d’accueil  
- **Résultat attendu :**  
  L’URL `http://blog.<IP>/` doit afficher le blog.

- **Résultat obtenu :**  
  L’URL `/blog` redirige automatiquement vers `/`, ce qui affiche le site principal au lieu du blog.

mettre screebshot

---

## 2. Description du système

### 🖧 Schéma réseau de l’infrastructure  
mettre screebshot

### 🧩 Logiciels utilisés  
- Docker Engine mettre version
- Nginx mettre version
- OS : Debian/Ubuntu mettre version

### ⚙️ Fichiers de configuration impliqués  
- `docker-compose.yml`  
  mettre fichier

- `nginx.conf`  
   mettre fichier

### 🚀 Instructions pour lancer l’infrastructure  
À partir d’un clone du repository sur le VPS :

```bash
git clone [<URL_DU_REPO>](https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-6.git/BugReport)
cd <REPO>
docker compose up -d --build
(à completer)
```

Le bug apparaît immédiatement après le démarrage.

---

## 3. Étapes pour reproduire le bug

1. Cloner le repository sur un VPS propre.  
2. Lancer l’infrastructure avec :  
   ```bash
   docker compose up -d
   ```
3. Accéder à l’URL :  
   ```
   http://<IP>/blog
   ```
4. Constater que le blog ne s’affiche pas et que l’utilisateur est redirigé vers la page d’accueil.  
5. Vérifier les logs Nginx :  
   ```bash
   docker logs nginx
   ```
6. Vérifier le contenu réellement servi par le conteneur blog :  
   ```bash
   docker exec -it blog ls /usr/share/nginx/html
   ```

---

