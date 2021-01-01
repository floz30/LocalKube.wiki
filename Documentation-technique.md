# Sommaire
- [Présentation](#presentation)
  * [LocalKube](#localkube)
  * [Composition](#composition)
  * [Fonctionnalités](#fonctionnalites)
  * [Dossiers utilisés](#dossiers-utilises)
- [Technologies utilisées](#technologies-utilisees)
  * [Docker](#docker)
  * [Serveur Web](#serveur-web)
  * [Sérialisation/dé-sérialisation JSON](#serialisation-deserialisation-json)
  * [Création d'image docker](#creation-image-docker)
  * [Persistance des logs](#persistance-des-logs)
    + [Base de données](#base-de-donnees)
    + [Librairie pour utiliser la base de données](#librairie-pour-utiliser-la-base-de-donnees)
  * [Outil de build](#outil-de-build)
  * [Test unitaires](#test-unitaires)
- [demo.jar](#demojar)
- [Fonctionnement](#fonctionnement)
  * [Service application](#service-application)
    + [Requête POST sur htpp://localhost:8080/app/start](#app-start)
    + [Requête POST sur htpp://localhost:8080/app/stop](#app-stop)
    + [Requête GET sur htpp://localhost:8080/app/list](#app-list)
  * [Service log](#service-log)
    + [Requête GET sur htpp://localhost:8080/logs/](#logs)
    + [Requête GET sur htpp://localhost:8080/logs/:timer](#logs-timer)
    + [Requête GET sur htpp://localhost:8080/logs/:timer/:filter](#logs-timer-filter)
  * [Service auto-scale](#service-auto-scale)
    + [Requête POST sur htpp://localhost:8080/auto-scale/update](#auto-scale-update)
    + [Requête GET sur htpp://localhost:8080/auto-scale/status](#auto-scale-status)
    + [Requête GET sur htpp://localhost:8080/auto-scale/stop](#auto-scale-stop)
- [Tests unitaires](#tests-unitaires)
- [Java Doc](#java-doc)
- [UML](#uml)
- [Choix techniques](#choix-techniques)
  * [Représentation d'une application](#representation-d-une-application)
  * [Représentation de la liste d'application](#representation-de-la-liste-d-application)
  * [Représentation d'un log](#representation-d-un-log)
  * [Représentation de l'auto-scale](#representation-de-l-auto-scale)
  * [Service port](#service-port)
  * [Operating system](#operating-system)
  * [local-kube-api](#local-kube-api)
  * [Application arrêtée par bug ou commande docker](#application-arretee-par-bug-ou-commande-docker)

<a name="presentation"></a>
# Présentation

<a name="localkube"></a>
## LocalKube

LocalKube est une application permettant le déploiement et le contrôle d'applications écrite en Java à l'intérieur de conteneurs docker. Elle fonctionne sur des versions à jour de windows et linux.

<a name="composition"></a>
## Composition

LocalKube est composée :
- D'une application serveur nommée local-kube composée de deux types de services REST : 
 - Des services REST permettant de contrôler les applications déployées par un utilisateur
 - Un service REST permettant la discussion entre LocalKube et les applications déployées
- D'une librairie cliente nommée local-kube-api qui est ajoutée dans chaque conteneur. Elle est accessible par chaque application déployée et peut discuter avec les services REST de discussion entre LocalKube et les applications déployées.

<a name="fonctionnalites"></a>
## Fonctionnalités

L'application permet de :
- Déployer et monitorer une application en créant un conteneur docker autour d'une application puis en démarrant une instance du conteneur docker. Gérer l'ensemble des instances de conteneurs docker lancées, c'est à dire, lister les instances en cours d'exécution et offre la possibilité de les arrêter.
- Regrouper l'ensemble des logs de chaque application et permet d'afficher une vue filtrée des logs.
- Démarrer et arrêter un service d'auto-scale qui permet d'assurer que le nombre d'instances d'une application qui tournent reste constant et supprimant ou démarrant de nouvelles instances.

<a name="dossiers-utilises"></a>
## Dossiers utilisés

- apps : contient les jars des applications à déployer.
- docker-images : contient les images docker créées par LocalKube.
- logs : contient la base de données logs.db.
- lib : contient local-kube-api.jar.

<a name="technologies-utilisees"></a>
# Technologies utilisées

<a name="docker"></a>
## Docker

[Docker Engine](https://docs.docker.com/engine/)

<a name="serveur-web"></a>
## Serveur Web

[Spring Boot version 2.3.4](https://spring.io/projects/spring-boot)

<a name="serialisation-deserialisation-json"></a>
## Sérialisation/dé-sérialisation JSON

[Jackson 2.11.3](https://github.com/FasterXML/jackson)

<a name="creation-image-docker"></a>
## Création d'image docker

[jib core 0.16.0](https://github.com/GoogleContainerTools/jib/tree/master/jib-core)

<a name="persistance-des-logs"></a>
## Persistance des logs 

<a name="base-de-donnees"></a>
### Base de données

[Sqlite JDBC 3.32.3.2 ](https://github.com/xerial/sqlite-jdbc)

<a name="librairie-pour-utiliser-la-base-de-donnees"></a>
### Librairie pour utiliser la base de données

[jdbi 3.16.0](http://jdbi.org/)

<a name="outil-de-build"></a>
## Outil de build

[Maven](https://maven.apache.org/)

<a name="test-unitaires"></a>
## Test unitaires

[JUnit 5.7.0](https://junit.org/junit5/)

<a name="demojar"></a>
# demo.jar

L'application demo.jar est une application web qui est présente dans le dossier app. Elle peut donc être déployé.
Il est possible de faire une requête GET sur http://localhost:port/ qui va renvoyer `Hello World !` et l'application va logger le message "GET on "/"".

<a name="fonctionnement"></a>
# Fonctionnement

<a name="service-application"></a>
## Service application

<a name="app-start"></a>
### Requête POST sur htpp://localhost:8080/app/start 

Exemple du corps de la requête :`{ "app" : "demo:8081" }`
\
\
LocalKube va vérifier si l'image de l'application demo existe déjà. Si c'est le cas elle va créer un conteneur docker, basé sur cette image, publié sur le port 8081. Sinon elle va créer l'image à partir de demo.jar qui devrait être présent dans le dossier apps. Et ainsi elle va créer un conteneur docker, basé sur la nouvelle image, publié sur le port 8081.
\
\
Réponse de la requête :
`
{
"id": 1,
"app": "demo:8081",
"port": 8081,
"service-port": 49152,
"docker-instance": "demo_1"
}
`
<a name="app-stop"></a>
### Requête POST sur htpp://localhost:8080/app/stop
Exemple du corps de la requête :`{ "id" : 1 }`
\
\
LocalKube va essayer de supprimer l'application ayant l'id 1. Si l'id 1 existe, l'application sera supprimée de LocalKube et de docker. Sinon un message d'erreur est envoyé en réponse.
\
\
Réponse de la requête :
`
{
"id": 1,
"app": "demo:8081",
"port": 8081,
"service-port": 49152,
"docker-instance": "demo_1",
"elapsed-time": "1m37s"
}
`
<a name="app-list"></a>
### Requête GET sur htpp://localhost:8080/app/list
LocalKube va renvoyer la liste des applications lancées.
\
\
Exemple de réponse de la requête :
`
[{
"id": 1,
"app": "demo:8081",
"port": 8081,
"service-port": 49152,
"docker-instance": "demo_1",
"elapsed-time": "1m37s"
},
{
"id": 2,
"app": "demo:8082",
"port": 8082,
"service-port": 49153,
"docker-instance": "demo_2",
"elapsed-time": "2m00s"
}
]
`
<a name="service-log"></a>
## Service log
<a name="logs"></a>
### Requête GET sur htpp://localhost:8080/logs/
LocalKube va renvoyer la liste de tous les logs enregistrés.
\
\
Exemple de réponse de la requête :
`
[{
"id": 1,
"app": "demo:8081",
"port": 8081,
"service-port": 49152,
"docker-instance": "demo_1",
"message": "GET on "/" ",
"timestamp": "2020-12-15T20:58:00.000Z"
},
{
"id": 2,
"app": "demo:8082",
"port": 8082,
"service-port": 49153,
"docker-instance": "demo_2",
"message": "GET on "/" ",
"timestamp": "2020-12-15T20:59:00.000Z"
}
]
`
<a name="logs-timer"></a>
### Requête GET sur htpp://localhost:8080/logs/:timer
`:timer` : entier correspondant à un nombre de minutes
\
\
LocalKube va renvoyer la liste des logs enregistrés depuis les `:timer` dernières minutes.
\
\
Exemple de réponse de la requête :
`
[{
"id": 1,
"app": "demo:8081",
"port": 8081,
"service-port": 49152,
"docker-instance": "demo_1",
"message": "GET on "/" ",
"timestamp": "2020-12-15T20:58:00.000Z"
},
{
"id": 2,
"app": "demo:8082",
"port": 8082,
"service-port": 49153,
"docker-instance": "demo_2",
"message": "GET on "/" ",
"timestamp": "2020-12-15T20:59:00.000Z"
}
]
`
<a name="logs-timer-filter"></a>
### Requête GET sur htpp://localhost:8080/logs/:timer/:filter
`:timer` entier correspondant à un nombre de minutes
\
`:filter`
- soit ById/:id `:id` étant un entier positif représentant l'id d'une application (exemple : 1).
- soit ByApp/:app `:app` étant une chaîne de caractère représentant le nom de l'application dans LocalKube (exemple : "demo:8081").
- soit ByInstance/:instance `:instance` étant une chaîne de caractère représentant le nom de l'instance docker de l'application (exemple : "demo_1").
- soit :value `:value` étant soit l'id, soit le nom, soit le nom de l'instance de l'applcation. 
\
\
LocalKube va renvoyer la liste des logs enregistrés depuis les `:timer` dernières minutes filtrés par `:filter`.
\
\
Exemple de réponse de la requête :
`
[{
"id": 1,
"app": "demo:8081",
"port": 8081,
"service-port": 49152,
"docker-instance": "demo_1",
"message": "GET on "/" ",
"timestamp": "2020-12-15T20:58:00.000Z"
},
{
"id": 2,
"app": "demo:8082",
"port": 8082,
"service-port": 49153,
"docker-instance": "demo_2",
"message": "GET on "/" ",
"timestamp": "2020-12-15T20:59:00.000Z"
}
]
`

<a name="service-auto-scale"></a>
## Service auto-scale
<a name="auto-scale-update"></a>
### Requête POST sur htpp://localhost:8080/auto-scale/update 
Exemple du corps de la requête :` {
       "todomvc:8081": 2,
       "demo:8083": 1
     }`
\
\
LocalKube démarre l'auto-scaling  s'il n'était pas déjà lancé sinon il ne fait que mettre à jour la configuration souhaitée.
LocalKube va vérifier, pour chaque application présentes dans la configuration du corps de la requête, si l'application existe déjà. Si c'est le cas alors LocalKube va chercher à scale l'application c'est à dire :
- si l'application était un conteneur alors le conteneur va être arrêtée et transformée en service pour pouvoir créer _n_ réplicas.
- si l'application était déjà un service alors elle sera juste scale pour avoir _n_ replicas.
\
Si l'application n'existe pas encore alors LocalKube va créer un service pour cette application avec _n_ réplicas.
LocalKube renvoit les actions qu'elle va entreprendre pour respecter de la configuration de scale souhaitée.

\
\
Réponse de la requête :
`
{
         "todomvc:8081": "need to start 1 instance(s)",
         "demo:8083": "need to stop 2 instance(s)"
       }
`
<a name="auto-scale-status"></a>
### Requête GET sur htpp://localhost:8080/auto-scale/status
LocalKube va renvoyer les actions qu'il lui reste à entreprendre pour respecter la configuration de scale souhaitée.
\
\
Exemple de réponse de la requête :
`
{
         "todomvc:8081": "no action",
         "demo:8083": "need to stop 1 instance(s)"
       }
`
<a name="auto-scale-stop"></a>
### Requête GET sur htpp://localhost:8080/auto-scale/stop
LocalKube va stopper l'auto-scaling mais il ne stoppe aucune des instances qui avaient été lancée.
LocalKube va renvoyer la configuration que l'auto-scaling respectait avant l'arrêt.
\
\
Exemple de réponse de la requête :
`
{
         "todomvc:8081": 2,
         "demo:8083": 1
}
`
<a name="tests-unitaires"></a>
# Tests unitaires
Seul les méthodes ne demandant pas de test d'intégration ont été testées avec des test unitaires (c'est à dire les méthodes qui n'implique pas l'utilisation de docker et des services web).
<a name="java-doc"></a>
# Java Doc 
LocalKube est complètement commentée, il est possible de générer la java doc avec un IDE approprié.
<a name="uml"></a>
# UML
![LocalKube dependencies](https://github.com/FlorianCahay/LocalKube/blob/master/doc/Dependencies.png "LocalKube dependencies")
![LocalKube classes](https://github.com/FlorianCahay/LocalKube/blob/master/doc/FieldsAndMethods.png "LocalKube classes")

<a name="choix-techniques"></a>
# Choix techniques
<a name="representation-d-une-application"></a>
## Représentation d'une application
### id
Le champ id d'une application est un entier permettant d'identifier chaque instance d'application. Chaque conteneur docker va avoir un id différent.
Chaque service docker va avoir un id différent mais les replicas créés par le service ne sont pas listés par LocalKube. 
Cette id s'incrémente automatiquement mais même si une application est stoppée, l'id ne décrémentera pas.
### app
Le champ app représente le nom de l'application et le port sur lequel l'application est publiée tout deux séparés par ":".
### port
Le champ port est le port sur lequel l'application est publié.
### service-port
Le champ service-port est le port privé que l'application va utilisé pour pouvoir discuter avec LocalKube.
### docker-instance
Le champ docker-instance est le nom que l'application va avoir sur docker. Soit le nom du conteneur si l'application est un conteneur docker. Soit le nom du service si l'application est un service docker.
### elapsed-time
Le champ elapsed-time est le temps depuis lequel l'application a été lancé.

<a name="representation-de-la-liste-d-application"></a>
## Représentation de la liste d'application
La liste d'application est une HashMap qui lie l'id d'une application à l'application respective. Les applications lancées et les applications stoppées sont stockées dans cette même map, un champ alive les différencies.

<a name="representation-d-un-log"></a>
## Représentation d'un log
Les logs sont sauvegardés dans la base de données avec un id,un message et un timestamp, mis à part l'id de l'application à laquelle le log est lié, aucune information liée à l'application n'est sauvegardée. La base données est présente dans le fichier logs.db du dossier logs/. La table log est vidée à chaque lancement de localkube.

### message
Le champ message est le message que l'application a loggé.
### timestamp
Le champ timestamp est le moment où le log a été émis.

<a name="representation-de-l-auto-scale"></a>
## Représentation de l'auto-scale
L'auto-scale est une HashMap qui  lie le nom de chaque application (présente dans la configuration demandée) à un nombre d'instances.

<a name="service-port"></a>
## Service port
A chaque ajout d'une application un port privé libre est cherché et attribué à cette application. Ainsi on demande à LocalKube de se mettre à écouter, en plus du port public 8080, le port privé attribué. Dès que l'application est arrêté LocalKube arrête d'écouter sur ce port privé.

<a name="operating-system"></a>
## Operating system
Pour pouvoir permettre le fonctionnement de LocalKube sur Windows et Linux. Nous avons ajouté des classes qui s'occupent de gérer les différents fonctionnement tels que les commandes sur l'interpréteur ou encore l'adressage IP.

<a name="local-kube-api"></a>
## local-kube-api 
C'est une librairie qu'il est possible de load avec un ServiceLoader. Avant de pouvoir logger, il faut ,à l'aide d'une LocalKubeConsumingFactory, créer un LocalKubeConsuming qui aura un champ service port pour pouvoir communiquer avec LocalKube. Le service port de chaque application est accessible en argument, il suffit de récupérer la valeur de l'option `--service.port` (voir application demo).

<a name="application-arretee-par-bug-ou-commande-docker"></a>
## Application arrêtée par bug ou commande docker
Avant chaque requête reçu, LocalKube vérifie (à l'aide d'un Interceptor) si une application n'a pas été arrêté, si c'est le cas elle sera supprimée de docker et vu comme une application stoppée dans LocalKube.