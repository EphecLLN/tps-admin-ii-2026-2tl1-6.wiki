# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 
- VPS de stéfan Troch : DNS MASTER
- VPS de Matthieu Decrème : Site web statique + dynamique

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 
Sur le vps : 
```
/home/user/web/
├── Dockerfile
├── nginx.conf
├── www/
│   └── index.html
└── blog/
    └── index.html
```

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site
> Dockerfile (on part d'une image nginx, sur laquelle on vient y mettre un fichier conf) : 
```
FROM nginx:latest

COPY nginx.conf /etc/nginx/nginx.conf
```





- le Virtual Hosting
> nginx.conf (2 virtuals hosts (blog & www) gestion des logs aussi.

```
events {
}

http {
        log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
                        '"$request" $body_bytes_sent';

        server {
                listen          80;
                server_name     www.l1-6.ephec-ti.be;
                index           index.html;
                root            /var/www/html/www/;
                access_log      /dev/stdout log_per_virtualhost;
        }
        server {

                listen          80;
                server_name     blog.l1-6.ephec-ti.be;
                index           index.html;
                root            /var/www/html/blog/;
                access_log      /dev/stdout log_per_virtualhost;
        }
}
```

- la configuration des logs. 
``` 
log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
                        '"$request" $body_bytes_sent'; 
```
> Dans chaque serveur on vient rajouter   ``` access_log      /dev/stdout log_per_virtualhost; ```


Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  



