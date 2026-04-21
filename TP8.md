# **TP8 : Haute disponibilité et optimisation des performances [Version courte]**
## **1. Découverte Docker Swarm**
- [X] Changer le hostname des VPS.

`sudo hostnamectl set-hostname <votre hostname`
- [X] initialiser un Swarm

```docker swarm init```

- [X] Rajouter un node manager

```docker swarm join-token manager```

Comment changer le type d’un node?
Quelles commandes docker node sont disponibles, et lesquelles pourraient vous être utiles ?


## 2. Un nouveau service Web pour WoodyToys
### 2.1. Découverte de l’application

Déploiement de l’application sur Docker Swarm (fichier YML modifié) : 
```
version: "3.9"

services:
  db:
    image: erreur504/woody_database
    cap_add:
      - SYS_NICE
    environment:
      MYSQL_DATABASE: woody
      MYSQL_ROOT_PASSWORD: pass
    ports:
      - "3306:3306"
    networks:
      - woodytoys

  api:
    image: erreur504/woody_api
    depends_on:
      - db
    networks:
      - woodytoys



  front:
    image: erreur504/woody_front
    networks:
      - woodytoys


  reverse:
    image: erreur504/woody_rp
    ports:
      - "125:8080"
    depends_on:
      - front
      - api
    networks:
      - woodytoys


networks:
  woodytoys:
    driver: overlay
    attachable: true

```
## 3. Analyse de la robustesse

### Mettez en place un round-robin sur votre DNS en associant trois records A au nom DNS associé à votre application.

```
woodytoys       IN      A       91.134.137.7
woodytoys       IN      A       91.134.138.142
woodytoys       IN      A       91.134.137.232
```
## 4. Analyse et ajustement des performances

### Campagne de mesures
- [x] 1. Page initiale
```
petit-poney@ctl:~/bind/zones$ curl -o /dev/null -s -w "Temps: %{time_total}s\n" http://www.l1-6.ephec-ti.be:125/
Temps: 0.043070s
```
> resultat OK

- [x] 2. Short computation (10 fois)

```
petit-poney@ctl:~/bind/zones$ for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" http://www.l1-6.ephec-ti.be:125/api/misc/time
done
Temps 1: 0.021392s
Temps 2: 0.011394s
Temps 3: 0.009364s
Temps 4: 0.022651s
Temps 5: 0.032978s
Temps 6: 0.033283s
Temps 7: 0.009422s
Temps 8: 0.043857s
Temps 9: 0.009190s
Temps 10: 0.041357s
```
> OK

- [x] 3. Heavy computation (10 fois)
```
for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
done
Temps 1: 5.017307s
Temps 2: 5.040183s
Temps 3: 5.011558s
Temps 4: 5.023730s
Temps 5: 5.038022s
Temps 6: 5.012466s
Temps 7: 5.040495s
Temps 8: 5.033547s
Temps 9: 5.011026s
Temps 10: 5.011724s
```
> Lent

- [x] 4. Get Last Product (10 fois)
```
 for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" http://www.l1-6.ephec-ti.be:125/api/products/last
done
Temps 1: 15.070332s
Temps 2: 15.077205s
Temps 3: 15.058187s
Temps 4: 15.074422s
Temps 5: 15.076749s
Temps 6: 15.049794s
Temps 7: 15.047632s
Temps 8: 15.069613s
Temps 9: 15.044737s
Temps 10: 15.074213s
```

> TRES LENT


- [x] 5. Order Product (10 fois)

```
for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/orders/do?order=test"
done
Temps 1: 5.102141s
Temps 2: 5.076902s
Temps 3: 5.068839s
Temps 4: 5.055037s
Temps 5: 5.084530s
Temps 6: 5.095389s
Temps 7: 5.091069s
Temps 8: 5.075593s
Temps 9: 5.060365s
```

> LENT

Augmentons les replicas de l'api

``` docker service scale woodytoys_api=5
petit-poney@ctl:~/woodytoys/services$ for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test" &
done
wait
[1] 1983520
[2] 1983521
[3] 1983522
[4] 1983523
[5] 1983524
[6] 1983525
[7] 1983526
[8] 1983527
[9] 1983528
[10] 1983529
Temps 2: 5.015054s
Temps 5: 5.020908s
Temps 10: 5.022243s
Temps 1: 5.024346s
[1]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[2]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[5]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[10]+  Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
Temps 4: 10.014644s
Temps 7: 10.012557s
Temps 9: 10.016026s
Temps 8: 10.032503s
Temps 6: 15.015702s
Temps 3: 15.017840s
[3]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[4]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[6]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[7]   Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[8]-  Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"
[9]+  Done                    curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test"

```


* Est-ce que l’augmentation du nombre de replicas résout certains problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification. Pour chacune des limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité).
 > Oui nous avons un gain de temps surtout pour le Heavy computation. On passe de  2 requetes simultanées a 4. Les paliers changent eux aussi. Avant nous avions des paliers de 5 a 30 sec et maintenant de 5 a 15 sec. En cherchant un peu sur intenet, je me rend compte que le load balancing ne sera jamais parfait. la balance n'est pas équitablement repartie sur chaque replicas.
> Pour Get LAst product; ça ne change rien, la requête SQL est celle qui ralenti tout... Ici préférer l'implémentation d'une cache.


* Est-ce qu’il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: healthchecks(pour l’api) et placement constraint (pour la base de données))
> Replicas niveau API + CACHE + health check


* Dans les fonctionnalités de notre application, lesquelles pourrions-nous améliorer grâce à un mécanisme de cache ?

> La base de donnée ( les requetes GET par exemple)

 amélioration significative de la heavy computation :

```
petit-poney@ctl:~/woodytoys/services/api$ for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" "http://www.l1-6.ephec-ti.be:125/api/misc/heavy?name=test" &
done
[1] 2223024
[2] 2223025
[3] 2223026
[4] 2223027
[5] 2223028
[6] 2223029
[7] 2223030
[8] 2223031
[9] 2223032
[10] 2223033
petit-poney@ctl:~/woodytoys/services/api$ Temps 5: 5.048662s
Temps 8: 5.044316s
Temps 2: 5.044854s
Temps 1: 5.051852s
Temps 3: 5.041476s
Temps 9: 5.046018s
Temps 7: 5.051808s
Temps 6: 5.042591s
Temps 4: 5.047390s
Temps 10: 5.041914s

```

GET LAST PRODUCT CEST ENCORE PLUS FOU
```
petit-poney@ctl:~/woodytoys/services$  for i in {1..10}; do
  curl -o /dev/null -s -w "Temps $i: %{time_total}s\n" http://www.l1-6.ephec-ti.be:125/api/products/last
done
Temps 1: 15.129092s
Temps 2: 0.061271s
Temps 3: 0.023736s
Temps 4: 0.011268s
Temps 5: 0.011016s
Temps 6: 0.027447s
Temps 7: 0.043244s
Temps 8: 0.009826s
Temps 9: 0.028492s
Temps 10: 0.032788s
```




### Commandes utiles

* Vérifier  le contenu du swarm : ```docker info```
* lister les nodes: ```docker node ls```
* passer un hôte manager: ```docker node promote```
* passer un manager worker: ```docker node demote```