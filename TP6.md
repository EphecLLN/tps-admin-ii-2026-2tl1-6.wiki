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

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?
>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 



## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 