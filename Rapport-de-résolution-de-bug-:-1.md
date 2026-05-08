
# Rapport de résolution de bug 

- Nom du groupe : L1-6
- Auteurs du rapport : Matthieu Decreme, Stefan Troch, Benjamin Junion
- Lien vers l'issue Github du bug considéré : [Issue du groupe](https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-4/issues/2)

## 1. Retour sur la reproduction du bug

### Création d'un docker-compose 
J'ai crée un docker compose pour facilité le lancement des containers car il n'y en avait pas.
```
services:

  web:
    build: ./web
    container_name: web
    ports:
      - "80:80"
    depends_on:
      - php
  php:
    build: ./php
    container_name: php
```
> Je fais exactement se qu'il dise de faire dans le Issue 

### Pas de site web ?
il propose de les lancers via des DockerFiles mais ceux ci copie juste des configurations 
```
FROM nginx:latest

COPY config/nginx.conf /etc/nginx/nginx.conf
```
Il n'y a donc pas de page web copié ou même de volume crée. 
Donc pas de site web  

### Le bind
Ils nous donnent leur propre configuration dns mais on n'a pas la même vis à vis de ce qu'il y ait demandé en cours. 
Je prend donc la décisions de le faire tournée en localhost.

Comme montré ci dessous, je ne change que la partie `listen 80;server_name localhost;` 
```
events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

#pr les logs 
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
                                   '"$request" $body_bytes_sent';

#pr les logs aussi
    access_log /dev/stdout log_per_virtualhost;

    server {
        listen 80;
       
        server_name localhost;

        location / {
            root /var/www/html/www;
            index index.html;
        }
#location en dessous est pr php, si besoin le mettre dans blog en changeant l'empacement (remplacer www par blog)
	location ~* \.php$ {
            fastcgi_pass 172.17.0.5:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME /var/www/html/www$fastcgi_script_name;
        }
    }
}

```

### Pas de db ? 
Je n'ai que le container pour la communication php 
et pas d'entry point 
```
FROM php:8.3-fpm 
RUN docker-php-ext-install mysqli

```

## 2. Analyse des problèmes

### *Premier symptome*
- *Commande : depuis /server, docker compose up --build 
- *Résultat obtenu : tous se build mais pas de site ni de db  
- *Conclusions : Je ne peux pas reproduire le bug si rien ne se lance correctement selon leur instruction
- Screenshots : 
<img width="1143" height="340" alt="image" src="https://github.com/user-attachments/assets/4356ca77-cf3f-47ae-88a1-075d96400d69" />
<img width="2125" height="112" alt="image" src="https://github.com/user-attachments/assets/cd118d13-0878-46ff-bad5-106bfca86bbc" />

### *Deuxième symptôme*
- *Commande : je vais sur mon localhost/index et sur mon localhost/products.php
- *Résultat obtenu : 
<img width="1000" height="539" alt="image" src="https://github.com/user-attachments/assets/a3c5de25-7252-4ccd-b66b-c1a6612370b6" />
<img width="1000" height="539" alt="image" src="https://github.com/user-attachments/assets/aa0e9391-ba1d-4ff0-824f-1c8e4e81d89e" />

- *Conclusions : Je ne peux consulter le catalogue 
## 3. Explication des problèmes 

### Détaillez ici ce qui posait problème  : 
- *Le bug en lui-même : Pas de site copier ou volumes bind * 
- *L'explication : Si Nginx revoit vers un dossier vide car pas de fichier copy au build il ne pourra pas répondre au GET du client *  

### Détaillez ici ce qui posait problème  :
- *Le bug en lui-même : Pas de db ni entrypoint* 
- *L'explication : Sans DB, le container PHP-FPM ne peut pas communiquer avec la DB qui devrait executer un entrypoint pour pouvoir avoir les données de base*  

### Détaillez ici ce qui posait problème  : 
- *Le bug en lui-même : Le index.html essaye de faire du php * 
- *L'explication : le index.html essaye d'executer du php mais le html ne sait pas faire ça* 

### Détaillez ici ce qui posait problème  :
- *Le bug en lui-même : le fichier php renvoit juste les info php * 
- *L'explication : Le products.php fait juste `<?php phpinfo(); ?>`* 

# 4. Correction du bug

## Premier bug : 
- Mettre un copy de la page web et un volume pour faire des modifications dessus sans redémarré le container

## Deuxieme bug : 
- Mettre une db comme demandé dans le cour : MariaDB avec un entrpoint pour executer le .sql 
## Troisieme bug : 
- Le index.html essaye de faire du php 
## Quatrième bug : 
- Le products.php renvoit les infos de php et pas la liste qui devrait renvoyer 

# 5. Validation

## Procédure

1. Site web et db 
- Je corrige tout ça avec mon docker compose 
```
services:

  web:
    build: ./web
    container_name: web
    ports:
      - "80:80"
    volumes:
      - ./web/html/www/:/var/www/html/www
    depends_on:
      - php
  php:
    build: ./php
    container_name: php
    volumes:
      - ./web/html/www/:/var/www/html/www
  db:
    image: mariadb:10.5
    container_name: db
    environment:
      MYSQL_ROOT_PASSWORD: mypass
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./php/db/woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
      - dbdata:/var/lib/mysql
volumes:
  dbdata:
```
2. Le php
- Je change l'index pour pas qu'il execute du php et je met le code php dans le fichier php
```
<html>
<style>
   table,
   th,
  td {
     padding: 10px;
     border: 1px solid black;
     border-collapse: collapse;
  }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>
    <a class="btn" href="products.php">Voir le catalogue</a>
</table>
</body>
</html>
```

```<?php
// --- Connexion DB ---
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = 'db'; // nom du conteneur MySQL

$connect = mysqli_connect($dbhost, $dbuser, $dbpass)
    or die("Unable to connect to '$dbhost'");

mysqli_select_db($connect, $dbname)
    or die("Could not open the database '$dbname'");

$result = mysqli_query($connect, "SELECT id, product_name, product_price FROM products");
?>

<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Catalogue WoodyToys</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f7f7f7;
            margin: 0;
            padding: 40px;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
        }

        table {
            width: 80%;
            margin: auto;
            border-collapse: collapse;
            background: white;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        th {
            background: #4CAF50;
            color: white;
            padding: 12px;
            text-align: left;
        }

        td {
            padding: 12px;
            border-bottom: 1px solid #ddd;
        }

        tr:hover {
            background: #f1f1f1;
        }

        .back {
            display: block;
            width: fit-content;
            margin: 20px auto;
            text-decoration: none;
            padding: 10px 20px;
            background: #4CAF50;
            color: white;
            border-radius: 5px;
        }

        .back:hover {
            background: #45a049;
        }
    </style>
</head>

<body>

<h1>Catalogue des Produits</h1>

<table>
    <tr>
        <th>ID</th>
        <th>Nom du produit</th>
        <th>Prix (€)</th>
    </tr>

    <?php while ($row = mysqli_fetch_assoc($result)) : ?>
        <tr>
            <td><?= $row['id'] ?></td>
            <td><?= $row['product_name'] ?></td>
            <td><?= $row['product_price'] ?></td>
        </tr>
    <?php endwhile; ?>

</table>

<a class="back" href="index.html">Retour à l'accueil</a>

</body>
</html>
```

## Vérification
- Tout est accessible
<img width="982" height="330" alt="image" src="https://github.com/user-attachments/assets/11b996fa-6247-436d-82ae-acad922d5c78" />
<img width="2631" height="930" alt="image" src="https://github.com/user-attachments/assets/1aafd1ef-1de7-49e1-b683-51f860521272" />

