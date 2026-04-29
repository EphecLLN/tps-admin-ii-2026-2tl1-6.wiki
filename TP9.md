# **Microservices et Message Broker**

## 1. Microservices


- [X] **Modifiez votre docker-compose.yaml pour ne plus avoir une seule API, mais un ensemble de micro-services, chacun étant dédié à une fonctionnalité / un groupe de endpoints.**
> j'ai rajouté une api ORDERS et une api Product. j'ai donc 2 contenairs en plus 
````
  orders:
    image: erreur504/woody_order
    depends_on:
      - db
    networks:
      - woodytoys
    deploy:
      replicas: 1

  products:
    image: erreur504/woody_products
    depends_on:
      - db
    networks:
      - woodytoys
    deploy:
      replicas: 1
````
> J'ai donc créé 2 sous dossiers (product / order) pour lesquels j'ai simplement copié le code de l'API (pour faire simple évidement)
- [X] **Editez la configuration de votre nginx pour qu’il effectue le routage vers les containers “API/Flask” adéquats, en fonction du endpoint. Vous trouverez ci-dessous un exemple de configuration `nginx` sur lequel vous pouvez vous baser.**
> ici j'ai donc redirigé via le reverse proxy en fonction de du chemin spécifié par l'utilisateur
```
   location /api/orders {
    proxy_pass $order_upstream;
  }
   location /api/products {
    proxy_pass $products_upstream;
  }
```

- [X] **Réfléchissez à un “scaling” de chaque microservice indépendamment des autres. Quels endpoints pourraient être les plus sollicités ou les plus lents ?**
> les plus lents sont ceux qui demandent une "heavy computation" donc lors du order, ou de la création du produit. Il suffirait dans mon docker compose d'augmenter le nombre de réplicas. Je ne l'ai pas fait ici car je ménage nos montures.
- [ ] **Vérifiez expérimentalement que les endpoints sont à présent indépendant les uns des autres. Consignez vos observations sur le wiki.**

## 2. Communication Asynchrone
- [X] **Identifiez, dans les bottlenecks vus précédemment, ceux qui pourraient être améliorés grâce à un Message Broker (il y a des indices dans le code) : certaines parties du code sont lentes et bloquantes, il serait intéressant de les confier à un processus ou un service séparé (ex : container Python).**
> le gros bottleneck se trouve lors de la création d'une commande. j'y ai fait le nécéssaire


- [X] **Ajouter un container RabbitMQ, qui jouera le rôle de file d’attente**
```

  rabbitmq:
    image: rabbitmq:3-management
    networks:
      - woodytoys
    ports:
      - "15672:15672"
```
> la publication du port n'est pas nécessaire mais me permet d'avoir acces a l'admin panel et de surveiller via l'interface graphique ce qu'il se passe.
- [X] **Modifier le code “producteur de message” pour qu’il envoie un message au lieu d’appeler la fonction lourde qu’on souhaite découpler du code principal.**
```
    # TODO TP10: this next line is long, intensive and can be done asynchronously ... maybe use a message broker ?
    connection = pika.BlockingConnection(
        pika.ConnectionParameters(host='rabbitmq')
    )
    channel = connection.channel()

    channel.queue_declare(queue='orders')


    channel.basic_publish(exchange='',routing_key= 'orders', body= f'{product},{order_id}')
    connection.close()
    #message instant envoyé a l'utilisateur
    return f"Your order {order_id} : {product} is being processed, be patient "

```
- [X] **jouter un ou plusieurs containers “consommateur”, dont le rôle sera de surveiller la file d’attente. Á la réception d’un message, le consommateur exécute la fonction “lente”. (Note : ces containers auront besoin de la librairie “woody.py” disponible dans le code de l’API).**
> Création des container consommateurs.
> Le container order, repond avec le message broker et transmet la demande au container consommateur qui simule la création de commande avec la fonction make_heavy_validation. Mes containers s'appellent worker.
```petit-poney@ctl:~/woodytoys/services/worker$ cat worker.py
import pika
import time
import woody

# connection pika pika
def connect_rabbit():
    while True:
        try:
            connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
            print('ouf on est connecté')

            return connection
        except:
            print('pas connecte')
            time.sleep(5)

connection = connect_rabbit()
channel = connection.channel()
channel.queue_declare(queue='orders')

# le callback a chaque call (logique)
def callback(ch, method, properties, body):

# ici mon erreur ca va envoyer un body en byte donc faut décoder.
    message = body.decode()

    print(f"message recu : {message}")

# fonction lente appellée ici:
    product, order_id = message.rsplit(',', 1)
    status = woody.make_heavy_validation(product)
    woody.save_order(order_id,status,product)
    print(f"commande terminée {order_id} : {product} avec comme status : {status}")

# déprécié,2 eme bug putain channel.basic_consume(callback, queue='orders', no_ack = True)
channel.basic_consume(queue='orders', on_message_callback = callback, auto_ack=True)


print('worker fonctionn')
channel.start_consuming()
```
> Ici l'utilisation de l'IA a été requise. En effet j'ai eu pas mal de soucis et j'ai du debug. 
* Erreur n°1 j'avais oublié que chaque création de commande faisiat appel au service order et plus a l'API directement
* L'IA ma conseillé de créér une boucle car parfois mon worker crash, car rabbitmq n'avait pas eu le temps de se lancer, pas sur que cette boucle est indispensable, apres ça fait une mesure de fiabilité supplémentaire.
* J'oubliais de decoder mon json
* la function basic_consume donnée dans l'énoncé du TP est dépréciée.
`# déprécié,2 eme bug putain channel.basic_consume(callback, queue='orders', no_ack = True)
channel.basic_consume(queue='orders', on_message_callback = callback, auto_ack=True)`

- [X] **Validez votre implémentation : est-ce que l’utilisateur perçoit le gain en performance? Est-ce que l’opération “lente” est toujours correctement effectuée? Et est-ce que ce système tient la montée en charge? Documentez vos observations sur votre wiki.**
<img width="748" height="101" alt="image" src="https://github.com/user-attachments/assets/0c78659b-1737-4391-9d94-840b82cd6aaa" />

> le message apparait instantanément.

## 3. **API Gateway** 
- [ ] **Protégez votre api contre une utilisation abusive, en limitant le nombre de requêtes par minute (voir [ici](https://www.f5.com/company/blog/nginx/deploying-nginx-plus-as-an-api-gateway-part-2-protecting-backend-services/#rate-limit))**
> J'ai suivi le tuto du lien. J'ai modifié 2 points. le nombre de requetes de l'API a 15 
`limit_req_zone $binary_remote_addr zone=client_ip_10rs:1m rate=1r/s;
limit_req_zone $http_apikey zone=apikey_15rs:1m rate=15r/s;
`
probleme :
* Le nombre de requetes utilisateur ne me permet plus d'afficher l'image du site
<img width="647" height="97" alt="image" src="https://github.com/user-attachments/assets/d7903821-10b0-4666-8a59-c5a7fc31927e" />
> On a gagné en performances du coup 🥇 

> En me promenant sur des sites sombres 🕶️  j'ai trouvé la solution sans augmenter le nombre de reques : burst

` limit_req zone=client_ip_10rs burst=5; #burst autorise 5 req en plus mais conserve le 1r/s si je veux tt passer d'un coup => nodelay`






- [X] **Prouvez dans votre Wiki le bon fonctionnement de cette limitation, en effectuant des mesures adéquates et convaincantes.**

On a pu voir au préalable que le front est bine protégé.
Idéalemnt nous aurions besoin d'une clé API.
en attendant j'ai simplement appliqué la limit_req du client par son ip sur les autres routes

```
   location /api/orders {
    proxy_pass $order_upstream;
    limit_req zone=client_ip_10rs;
  }
   location /api/products {
    proxy_pass $products_upstream;
    limit_req zone=client_ip_10rs;
  }
location /api/misc/ {
    proxy_pass $api_upstream;
    limit_req zone=client_ip_10rs;
  }
```

> J'ai ensuite fait un test 🧪 

>j'ai un petit script qui va certainement trop vite mais qui montre très vite que la limite est très vite atteinte

`
for i in {1..6}; do curl -s -o /dev/null -w "%{http_code}\n" "http://woodytoys.l1-6.ephec-ti.be:125/api/orders/do?order=pizza"; done
200
200
429
429
429
429
`

<img width="717" height="355" alt="image" src="https://github.com/user-attachments/assets/d8a2a385-771b-40d1-a911-7e6e87db5011" />

> Le test va trop vite pour respecter le burst.

> sur la photo j'ai spam le bouton. 

## **4.Et si on veut aller plus loin ?** 🪐
> Etant donné que c'est un apprentissage, je vais m'arreter la. Mais dans le lien fourni, nous pourrions aussi imposer une limite sur les request method (get,put,...)
les autres méthodes comme le controle limité des ressources ou des méthodes n'a pas lieu d'être présent dans cet exercice.