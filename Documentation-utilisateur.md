# Sommaire
- [Présentation du produit](#presentation-du-produit)
- [Application serveur : local-kube](#application-serveur-local-kube)
  * [Présentation des services REST permettant de contrôler les applications déployées](#presentation-des-services-rest-apps)
    + [Démarrer une application](#demarrer-une-application)
    + [Arrêter une application](#arreter-une-application)
    + [Lister toutes les applications actuellement en marche](#lister-toutes-les-applications)
    + [Démarrer ou changer la configuration de l'_auto-scale_](#demarrer-ou-changer-la-configuration-de-l-auto-scale)
    + [Obtenir les actions que doit effectuer l'_auto-scale_](#obtenir-les-actions-que-doit-effectuer-l-auto-scale)
    + [Arrêter l'_auto-scale_](#arreter-l-auto-scale)
  * [Présentation des services REST permettant d'afficher les logs](#presentation-des-services-rest-logs)
    + [Afficher tous les logs](#afficher-tous-les-logs)
    + [Afficher tous les logs émis depuis `:time` minutes](#afficher-tous-les-logs-emis-time)
    + [Afficher tous les logs émis depuis `:time` minutes et filtrés grâce à `:filter`](#afficher-tous-les-logs-emis-time-filter)
- [Librairie cliente : local-kube-api](#librairie-cliente-local-kube-api)
  * [Contenu](#contenu)
  * [Utilisation](#utilisation)
- [Erreurs possibles](#erreurs-possibles)

<a name="presentation-du-produit"></a>
# Présentation du produit

LocalKube est une application permettant le déploiement et le contrôle d'applications écrite en Java à l'intérieur de conteneurs docker.
\
\
LocalKube fonctionne sur **Unix** et **Windows**.
\
\
Localkube est composée :
- d'une **application serveur nommée local-kube**
- d'une **librairie cliente nommée local-kube-api**

<a name="application-serveur-local-kube"></a>
# Application serveur : local-kube

<a name="presentation-des-services-rest-apps"></a>
## Présentation des services REST permettant de contrôler les applications déployées

<a name="demarrer-une-application"></a>
### Démarrer une application

Afin de démarrer une application, il faut que son fichier `.jar` soit dans le dossier `/apps`.
Après il suffit de faire une requête **POST** sur l'url `/app/start` avec un fichier JSON contenant le **nom de l'application et le numéro de port** sur lequel l'application doit être accessible depuis l'extérieur.
\
Se référer [ici](https://github.com/FlorianCahay/LocalKube/wiki/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstart) pour avoir un exemple de fichier JSON.

<a name="arreter-une-application"></a>
### Arrêter une application

Afin d'arrêter une application déjà lancée, il suffit de faire une requête **POST** sur l'url `/app/stop` avec un fichier JSON contenant **l'identifiant de l'application** attribué par _**local-kube**_.
\
Se référer [ici](https://github.com/FlorianCahay/LocalKube/wiki/Documentation-technique#requ%C3%AAte-post-sur-htpplocalhost8080appstop) pour avoir plus d'explications à propos de la requête à faire.

<a name="lister-toutes-les-applications"></a>
### Lister toutes les applications actuellement en marche

Afin de lister toutes les applications qui sont actuellement en marche, il suffit de faire une requête **GET** sur l'url `/app/list`. Diverses informations liées aux applications seront alors retournées dans un fichier JSON.
\
Se référer [ici](https://github.com/FlorianCahay/LocalKube/wiki/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080applist) pour avoir un aperçu du fichier JSON retourné.

<a name="demarrer-ou-changer-la-configuration-de-l-auto-scale"></a>
### Démarrer ou changer la configuration de l'_auto-scale_

Vous avez la possibilité de mettre en marche un service d'_auto-scale_ qui permet d'assurer que le nombre d'instances d'une application qui tournent reste constant et supprimant ou démarrant de nouvelles instances.
\
\
Pour cela il suffit de faire une requête **POST** sur l'url `/auto-scale/update` avec un fichier JSON contenant **les noms des applications** qui seront gérées par l'_auto-scale_ et **le nombre d'instances** qui seront maintenues.

<a name="obtenir-les-actions-que-doit-effectuer-l-auto-scale"></a>
### Obtenir les actions que doit effectuer l'_auto-scale_

Vous avez la possibilité de connaître les actions que doit entreprendre l'_auto-scale_ afin de garder le bon nombre d'instances en marche grâce à une requête **GET** sur l'url `/auto-scale/status`.
\
\
Voici un exemple de retour :

```
{
    "todomvc:8081": "need to start 1 instance(s)",
    "demo:8083": "need to stop 2 instance(s)",
    "demo:8095": "no action" 
}
```

<a name="arreter-l-auto-scale"></a>
### Arrêter l'_auto-scale_

Vous pouvez arrêter le service d'_auto-scale_ grâce à la requête **GET** sur l'url `/auto-scale/stop`.  Les instances des applications qui étaient gérées par l'_auto-scale_ continuent de fonctionner normalement, seul l'_auto-scale_ est arrêté. 

<a name="presentation-des-services-rest-logs"></a>
## Présentation des services REST permettant d'afficher les logs

<a name="afficher-tous-les-logs"></a>
### Afficher tous les logs

On a la possibilité de récupérer tous les logs émis grâce à une requête **GET** sur l'url `/logs`.
\
\
Le retour de la requête est un fichier JSON, voir [ici](https://github.com/FlorianCahay/LocalKube/wiki/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080logs) pour plus d'informations.

<a name="afficher-tous-les-logs-emis-time"></a>
### Afficher tous les logs émis depuis `:time` minutes

On peut récupérer seulement les logs émis depuis un certain temps grâce à une requête **GET** sur l'url `/logs/:time`.
\
`:time` doit être un entier qui correspond à un nombre de minutes.
\
\
Le retour de la requête est un fichier JSON, voir [ici](https://github.com/FlorianCahay/LocalKube/wiki/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080logstimer) pour plus d'informations.

<a name="afficher-tous-les-logs-emis-time-filter"></a>
### Afficher tous les logs émis depuis `:time` minutes et filtrés grâce à `:filter`

On peut aussi choisir d'appliquer un filtre sur les logs émis depuis un certain temps grâce à une requête **GET** sur l'url `/logs/:time/:filter`.
\
`:time` doit être un entier qui correspond à un nombre de minutes. `:filter` peut correspondre à plusieurs format, l'ensemble des formats est disponible [ici](https://github.com/FlorianCahay/LocalKube/wiki/Documentation-technique#requ%C3%AAte-get-sur-htpplocalhost8080logstimerfilter).

<a name="librairie-cliente-local-kube-api"></a>
# Librairie cliente : local-kube-api

Cette librairie est ajoutée dans chaque conteneur docker. Elle est accessible par chaque application déployée et peut discuter avec les services REST de discussion entre LocalKube et les applications déployées.

<a name="contenu"></a>
## Contenu

Une seule méthode est disponible. Elle permet de d'envoyer un log depuis une application déployée vers _**local-kube**_ de manière sécurisée. Chaque application déployée utilise un port de service unique afin de pouvoir discuter avec _**local-kube**_.

![API](https://github.com/FlorianCahay/LocalKube/blob/master/doc/api_classes.png "local-kube-api")

<a name="utilisation"></a>
## Utilisation

Pour l'utiliser il faut se servir d'un service loader. En utilisant la méthode `void insertLog(String message)`, _**local-kube-api**_ envoie une requête **POST** à _**local-kube**_ contenant le message du log.
\
\
Le dossier [`/demo`](https://github.com/FlorianCahay/LocalKube/tree/master/demo) contient un exemple d'utilisation de l'api.

<a name="erreurs-possibles"></a>
# Erreurs possibles

1. `Error response from daemon: This node is already part of a swarm. Use "docker swarm leave" to leave this swarm and join another one.`
   - Avant le lancement de _**local-kube**_ assurez vous que le swarm de docker ne soit pas actif en faisant : `docker swarm leave --force`
2. `"J'ai modifié mon fichier .jar dans le dossier /apps mais j'ai l'impression que les changements ne sont pas effectifs dans local-kube"`
   - Quand vous lancez pour la première fois une application grâce à _**local-kube**_ une image docker va être créée. Si vous modifiez le `.jar` mais que le nom reste identique _**local-kube**_ ne va pas le savoir et va donc utiliser l'ancienne image docker. Pour régler ce problème il suffit de supprimer l'ancienne image qui se trouve dans le dossier `/docker-images`, ce qui obligera _**local-kube**_ a rebuilder une image.

