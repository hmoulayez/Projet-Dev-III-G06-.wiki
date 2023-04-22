# Architecture

![](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/architecture.png)

Le serveur Web est construit avec NodeJS et Express. Il gère les requêtes HTTP provenant du navigateur de l'utilisateur et communique avec l'application serveur et la base de données. L'application Serveur est également construite avec NodeJS et Express. Elle est responsable de la logique de l'application, y compris la gestion des requêtes reçues du serveur Web et la communication avec la base de données pour stocker et récupérer les données. La base de données est construite avec My sql. Elle stocke les informations sur les robes disponibles à la vente, les commandes passées et en cours et les infos client. Les composants Vus sont utilisés pour créer l'interface utilisateur de l'application. Ils sont exécutés dans le navigateur de l'utilisateur et interagissent avec le serveur Web via des requêtes HTTP.

* L'utilisateur interagit sur le site web avec son ordinateur. 
* L'utilisateur appel des nouvelles page donc ses nouvelles pages sont demandés au serveur par le frontend.
* Ensuite, le serveur demande à la base de donnée les données nécessaires pour charger ces pages (par exemple : les images des robes et les descriptions). 
* La base de donnée envoi les données nécessaires au serveur qui va charger ces pages 
* Les pages sont envoyé vers le frontend. 
* L'utilisateur peut voir les nouvelles pages chargées qu'il a appelées et interagir avec elle.

# Backend

Node.JS

1. Justification du choix

Pour le backend nous avons choisi Node JS pour plusieurs raisons.
Premièrement car Node JS permet de travailler un language de programmation connu de tous à savoir Javascript qui est normalement utilisé pour la création d'application au niveau frontend. De plus nous utilisons vue.js pour le frontend ce qui permet de travailler avec le même langage pour le frontend et le backend ce qui rend le travaille plus facile pour l'écriture du code et permettra d'éviter les erreurs de languages. Nous aurions pu prendre Fast API qui lui utilisait Python comme language mais Node JS est plus avantageux car plus rapide que Fast API dû au fait du moteur V8 de google sur lequel il est construit. Node JS possède une communauté plus importante car utilisée depuis plus longtemps ce qui donne accès à un plus grand nombre de modules et de packages.

2. Organisation du code

Le code du backend est structuré autour des dossiers et fichiers suivants : 

* config : le dossier config contient les fichiers de configuration pour l'application. Ces fichiers peuvent inclure des variables d'environnement, des clés d'API, des configurations de base de données, etc.

* controllers : le dossier controllers contient les fichiers qui définissent la logique de l'application. Ces fichiers sont responsables de la gestion de la logique de l'application, tels que la validation de données, la manipulation des modèles, etc.

* models : le dossier models contient les fichiers qui définissent les modèles de données de l'application. Ces fichiers sont responsables de la gestion de la communication avec la base de données de l'application, tels que les requêtes SQL, la validation de données, etc.

* routes : le dossier routes contient les fichiers qui définissent les routes de l'application. Ces fichiers sont responsables de la gestion des requêtes HTTP de l'application et de la communication entre les Controllers et les Views.

* app.js : le fichier app.js est le point d'entrée de l'application. Il est responsable de l'initialisation des dépendances, de la configuration de l'application et de la définition des routes. Il peut également inclure la définition des middlewares.

* server.js : le fichier server.js est responsable du lancement du serveur. Il crée une instance d'un serveur HTTP, écoute les requêtes sur un port spécifié et gère les erreurs.

* package.json : Ce fichier définit les dépendances de l'application et les scripts npm pour exécuter des tâches telles que le lancement de l'application ou la construction pour la production.

3. Diagramme de classes UML

![](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/UML.jpg)

Le client peut voir les robes, il peut inscrire et voir ses mensurations et voir ses commandes en cours ou passé. Chaque commande ne peut être lié à un seul produit et à un seul client si les clients ou le produit sont supprimés la commande disparaissent. La commande a aussi un statut d'avancement. Le produit lui est lié à une collection et une catégorie. Le produit ne peut avoir qu'une catégorie et une collection mais une collection et une catégorie peuvent être liées à plusieurs produits. Le produit peut aussi avoir zéro ou plusieurs avis sur le produit.


# Base de données

MySQL

1. Justification du choix

Pour la basse de donné nous avons choisi MySQL pour avoir une base de donné relationnel car dans nos donnés on a besoin de faire des relations pour le bon fonctionnement du site ( par exemple la relation entre chaque commande et le client qui passe commande).
De plus MySQL est facile d’utilisation et pour un petit site web de vente de robe il est bien adapté pour la taille de la base à donner du site. MySQL est aussi open source et donc gratuit donc pour la taille de l’entreprise et le budget du client. MySQL offre aussi une sécurité des donnés ce qui est important car des donnés sur les clients seront stockés comme l’adresse, le numéro et les mensurations. Et MySQL est très flexible car compatible avec plusieurs languages de programmation tel que java, python, PHP et etc. Ce qui fait que MySQL est un excellent choit pour cette situation. Si on compare MySQL à un concurrent comme par exemple mariaDB qui des avantage que MySQL n'a pas. Mais MySQL prend en charge les données JSON de base dans son logiciel ce que mariaDB ne fait pas de son côté. Et comme nous utilisons du JavaScript aussi bien en frontend qu'en backend cette feature est vraiment intéressante et utile pour ce projet.

2. Diagrammes


[Architecture DB](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/Architecture_de_la_DB.pdf)

Pour le diagramme de la base de donnée, nous avons créé une table produit qui représente chaque modèle de robe. chaque robe possède un nom, une description et des photos. Chaque modèle de robes est lié à une collection et à une catégorie. Un modèle peut aussi être relié à un ou plusieurs avis. Il y a aussi une table commande avec toutes les commandes passées ou en cours de préparation, chaque commande est liée à un modèle de robe et a un client. Une commande est liée aussi à des mensurations qui sont aussi liées à un client, mais la commande doit être bien lié à des mensurations, car un client peut avoir plusieurs mensurations (par exemple un client qui commande pour une autre personne avec des mensurations différentes). La table commande est reliée à une table statu qui indique l'avancement de la commande (en préparation, envoyée ...).