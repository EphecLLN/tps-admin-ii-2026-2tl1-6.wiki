# **Microservices et Message Broker**

## 1. Microservices


- [ ] Modifiez votre docker-compose.yaml pour ne plus avoir une seule API, mais un ensemble de micro-services, chacun étant dédié à une fonctionnalité / un groupe de endpoints.
- [ ] Editez la configuration de votre nginx pour qu’il effectue le routage vers les containers “API/Flask” adéquats, en fonction du endpoint. Vous trouverez ci-dessous un exemple de configuration `nginx` sur lequel vous pouvez vous baser.
- [ ] Réfléchissez à un “scaling” de chaque microservice indépendamment des autres. Quels endpoints pourraient être les plus sollicités ou les plus lents ?
- [ ] Vérifiez expérimentalement que les endpoints sont à présent indépendant les uns des autres. Consignez vos observations sur le wiki.

## 2. Communication Asynchrone
- [ ] Identifiez, dans les bottlenecks vus précédemment, ceux qui pourraient être améliorés grâce à un Message Broker (il y a des indices dans le code) : certaines parties du code sont lentes et bloquantes, il serait intéressant de les confier à un processus ou un service séparé (ex : container Python).
- [ ] Ajouter un container RabbitMQ, qui jouera le rôle de file d’attente
- [ ] Modifier le code “producteur de message” pour qu’il envoie un message au lieu d’appeler la fonction lourde qu’on souhaite découpler du code principal.
- [ ] jouter un ou plusieurs containers “consommateur”, dont le rôle sera de surveiller la file d’attente. Á la réception d’un message, le consommateur exécute la fonction “lente”. (Note : ces containers auront besoin de la librairie “woody.py” disponible dans le code de l’API).
- [ ] Validez votre implémentation : est-ce que l’utilisateur perçoit le gain en performance? Est-ce que l’opération “lente” est toujours correctement effectuée? Et est-ce que ce système tient la montée en charge? Documentez vos observations sur votre wiki.


## 3. API Gateway
- [ ] Protégez votre api contre une utilisation abusive, en limitant le nombre de requêtes par minute (voir [ici](https://www.f5.com/company/blog/nginx/deploying-nginx-plus-as-an-api-gateway-part-2-protecting-backend-services/#rate-limit))
- [ ] Prouvez dans votre Wiki le bon fonctionnement de cette limitation, en effectuant des mesures adéquates et convaincantes.
