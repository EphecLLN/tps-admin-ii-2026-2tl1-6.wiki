# TP6 : Sécurisation du service web public

Noms des auteurs :  Decreme Matthieu & Troch Stefan & Junion Benjamin

Date de réalisation : 23-03-26

# 2. Sécurisation serveur

Le docker-compose a bien été modifié pour récupéré les variables d'environnements adéquats pour que le script php modifié puisse les utiliser

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

-  Le docker-compose a bien été modifié pour crée deux sub-net : 
> Une DMZ pour le server php et le web. Un network pour le server db et le php

<img width="758" height="153" alt="image" src="https://github.com/user-attachments/assets/95d2950f-6b20-4e63-85df-7ae9a7874ca1" />

> le serv-web peut ping le serv-php mais ne connait pas serv-db

## 3.2. Configuration d'un utilisateur non privilégié

- Le fichier woodytoys.sql exécuté au lancement du serv-db a été modifié pour ajouter un user qui ne peut faire autre chose que SELECT

- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB.
Tout se que je sais c'est que ça fonctionne la 
 
## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
 Le docker-compose a bien été modifié pour crée un volume et le lier au container de la db

## 3.4. Logs de la DB

- docker logs serv-db 

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  
<img width="1314" height="63" alt="image" src="https://github.com/user-attachments/assets/e43c7458-4ade-45ad-ad7d-b3f6eef3af4d" />

<img width="1528" height="612" alt="image" src="https://github.com/user-attachments/assets/57dd4076-6648-48eb-b824-4146e1126611" />

<img width="825" height="104" alt="image" src="https://github.com/user-attachments/assets/5b1e2f70-16c5-4f77-ab96-d4a5a3741c83" />

<img width="1524" height="82" alt="image" src="https://github.com/user-attachments/assets/a8bf21dd-4902-4a5c-a1b0-415d0c838827" />


<img width="848" height="333" alt="image" src="https://github.com/user-attachments/assets/1fd50bae-b0ac-4f60-91ac-5701a71aa9ae" />


### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.

<img width="1005" height="249" alt="image" src="https://github.com/user-attachments/assets/7142dda1-32eb-44f0-8068-470a2917cb7f" />


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  
Alors j'ai mis en place dans mon dockerfile un entrypoint pour qu'il lance automatiquement apres sa création et son lancement la demande de certificat : 
```
#!/bin/bash

# 1. Start nginx in background
nginx &

# 2. Wait for nginx to be ready
sleep 3

# 3. Run certbot automatically
certbot --nginx \
  -d www-ekss.l1-6.ephec-ti.be \
  --email HE202579@students.ephec.be \
  --agree-tos \
  --non-interactive

# 4. Bring nginx to foreground
nginx -s reload

# 5. Keep container alive
tail -f /var/log/nginx/access.log
```

> entrypoint.sh
```
FROM nginx:1.26

# Ajout des packages utiles et update
RUN apt update
RUN apt install -y nano iproute2 net-tools iputils-ping certbot python3-certbot-nginx

# Copie de la configuration personnalisee
COPY nginx.conf /etc/nginx/nginx.conf

# Creation du repertoire pour le virtualhost
RUN mkdir -p /var/www/html/www
RUN mkdir -p /var/www/html/blog
RUN mkdir -p /home/root
#Copie de la page d'accueil par defaut
COPY www/index.html /var/www/html/www
COPY blog/blog-index.html /var/www/html/blog
#le script pour certbot
COPY ./entrypoint.sh /home/root
#pour les permission
RUN chmod +x /home/root/entrypoint.sh
#Entrypoint pour faire certbot
ENTRYPOINT ["/home/root/entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
```

> Mon Dockerfile
###Logs : 
#### Les Challenges ACME et le token utilisé : 
- `2026-03-23 20:40:38,591:INFO:certbot._internal.auth_handler:http-01 challenge for www-ekss.l1-6.ephec-ti.be` : le Challenge HTTP-01 (utilisé)
-le Challenge DNS-01 (pas utilisé)
-le Challenge TLS-ALPN-01 (pas utilisé)
- `"token": "vgABzTCVQ8izw952CtfYITLVafD6HPCiIYVb9Ols1dg",` : le token utilisé

#### la configuration nginx temporaire utilisée par certbot pour répondre au challenge : 
- après la ligne : `2026-03-23 20:40:38,602:DEBUG:certbot_nginx._internal.parser:Writing nginx conf tree to /etc/nginx/nginx.conf:`
```
events{
}
http{
server_names_hash_bucket_size 128;
include /etc/letsencrypt/le_http_01_cert_challenge.conf;
include /etc/nginx/mime.types;
log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
access_log /dev/stdout log_per_virtualhost;
server{rewrite ^(/.well-known/acme-challenge/.*) $1 break; # managed by Certbot


listen 80;
server_name www-ekss.l1-6.ephec-ti.be;
return 301 https://$host$request_uri;
location = /.well-known/acme-challenge/vgABzTCVQ8izw952CtfYITLVafD6HPCiIYVb9Ols1dg{default_type text/plain;return 200 vgABzTCVQ8izw952CtfYITLVafD6HPCiIYVb9Ols1dg.VAZwLf2VrErv-Zle0_3OQ-QjJkKWWEAAu0HUCN92bdE;} # managed by Certbot

}
server{rewrite ^(/.well-known/acme-challenge/.*) $1 break; # managed by Certbot


listen 443 ssl;
server_name www-ekss.l1-6.ephec-ti.be;
index index.html;
ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
root /var/www/html/www/;
location ~* \.php$ {
fastcgi_pass php:9000;
include fastcgi_params;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;}
location = /.well-known/acme-challenge/vgABzTCVQ8izw952CtfYITLVafD6HPCiIYVb9Ols1dg{default_type text/plain;return 200 vgABzTCVQ8izw952CtfYITLVafD6HPCiIYVb9Ols1dg.VAZwLf2VrErv-Zle0_3OQ-QjJkKWWEAAu0HUCN92bdE;} # managed by Certbot

}
server {
    listen 80;
    server_name blog-ekss.l1-6.ephec-ti.be;

    root /var/www/html/blog;
    index blog-index.html;
}

}
```

#### URL où se trouve le token sur votre serveur nginx :
- ```"url": "http://www-ekss.l1-6.ephec-ti.be/.well-known/acme-challenge/vgABzTCVQ8izw952CtfYITLVafD6HPCiIYVb9Ols1dg",```

#### Le certificat et ses parties : 
```
2026-03-23 20:40:53,923:DEBUG:certbot._internal.storage:Creating directory /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be.
2026-03-23 20:40:53,923:DEBUG:certbot._internal.storage:Writing certificate to /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be/cert.pem.
2026-03-23 20:40:53,924:DEBUG:certbot._internal.storage:Writing private key to /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be/privkey.pem.
2026-03-23 20:40:53,924:DEBUG:certbot._internal.storage:Writing chain to /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be/chain.pem.
2026-03-23 20:40:53,924:DEBUG:certbot._internal.storage:Writing full chain to /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be/fullchain.pem.
```
##### Dans le `/etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be.` : 
- `cert.pem.` : Certification du Serveur
- `privkey.pem.` : clé privée
- `chain.pem` : chaine intermédiaire
- `fullchain.pem.` : chaine intermédiaire + certificat

### Configuration ```nginx```: qu'est ce qui a changé? : 
Des parties de la config ont été modifié, Certbot l'a noté avec `# managed by Certbot`

```
    ssl_certificate /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www-ekss.l1-6.ephec-ti.be/privkey.pem; # managed by Certbot
```

> Extrait de ce qui a changé

### Vérification du site web si il possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
<img width="526" height="565" alt="image" src="https://github.com/user-attachments/assets/dbeec37e-9b5e-49a8-877a-a4b3500a1b6b" />


## 4.3.  Obtention manuelle d'un certificat pour le domaine

<img width="2539" height="843" alt="image" src="https://github.com/user-attachments/assets/2dd5c233-8138-440e-8b02-e99e86d91bff" />

- _acme-challenge.l1-6.ephec-ti.be. IN TXT "K5TE5bBUrAuyocp7TGAN_1oyC65OEJ0l1h_TFdhvYoA"

<img width="686" height="48" alt="image" src="https://github.com/user-attachments/assets/45bdadcf-a6dc-482a-a62d-169864f77d3c" />