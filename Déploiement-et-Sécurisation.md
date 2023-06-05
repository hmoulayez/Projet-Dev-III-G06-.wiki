# Déploiement

## Choix du serveur d'hébergement

Nous avons choisi d'héberger notre serveur chez AWS. Plus précisément, nous utilisons le service Lightsail d'AWS. C'est un service qui est préconfiguré pour le type d'environnement que l'on souhaite utilisé. Dans notre cas nous l'utilisons sous Linux adapté à Nodejs. Il y a un serveur Apache qui tourne derrière que nous ne gérons pas directement. Cependant, nous pouvons le faire en cas de besoin. Par exemple, pour le mapping des ports et la redirection de requetes http en https, nous avons du intervenir directement sur le serveur Apache. Ce choix se justifie surtout par le fait que notre application est d'assez petite taille et est destiné à un petite entreprise. Dans un premier temps, nous n'avons pas besoin de configuration particulièrement poussée pour les besoins de l'application. Cependant, si le besoin évolue à l'avenir, il n'y a aucun contrainte à configurer le serveur de façon adéquate. Le prix est également un des facteurs déterminant pour ce choix. En tant que nouveau clients, nous avons un an de service gratuit et ensuite nous pourrions choisir la tarification qui nous convient. De plus, Ligthsail propose une garantie de disponibilité de 99%. Cela est rendu possible grâce à la redondance de l'infrastructure. En plus de la sécurité qui est également garanti, il existe un support technique disponible 24/24. Lightsail ne prend en charge que notre Backend. 
En résumé, nous avons choisi Lightsail pour les raison suivantes: 
  * Gestion et déploiement simplifié
  * Evolutivité
  * Tarification compétitive
  * Disponibilité du support technique
Pour le frontend, nous utilisons Render qui est une plateforme adapté au déploiement d'application Vuejs. L'utilisation de la plateforme est gratuite en dessous d'une certaine limite d'utilisation. 

## Technique de déploiement

### Déploiement serveur Node

Avec Ligthsail, le déploiement est assez simple. Pour cela, il faut : 

1. **Créer une nouvelle instance**. Dans notre cas, c'est une instance Linux adapté au déploiement d'application NodeJS.
2. **Cloner le repository git sur la VM**. 
3. **Lancer le serveur**. Après avoir installer les dépendances nécessaires, le serveur peut déjà être lance par un simple 'npm run start'. Cependant, avec cette commande, il s'arrêtera à chaque fois que l'on fermera le terminal de connexion. Pour le lancer de façon permanente, il faut utiliser la commande 'forever' qui garantit la disponibilité du serveur en tout moment meme quand l'instance est redémarrée. 
4. **Ouvrir le port** sur lequel on souhaite que notre serveur soit joignable. Un peu plus loin, on verra que cette étape n'est pas nécessaire et n'est pas la bonne manière de faire. Pour rappel, les ports 80 et 443 sont ouvert par défaut sur Lightsail. On oeut soit les utiliser ou en ouvrir d'autre.

### Déploiement Front

Le frontend est déployé grâce à la plateforme Render. Pour ce faire, il fallait : 

1. **Build l'application Vuejs** : au moyen de la commande 'npm run build' un repertoire dist est créé à la racine de l'application. C'est ce dernier qui contient les fichiers qui nous serviront pour le déploiement. 
2. **Créer une nouvelle** instance sur Render. 
3. **Connecter l'instance à un repository Git**. 
4. **Choisir la branche** à partir de laquelle se fera le déploiement
5. **Indiquer le fichier contenant les fichier de déploiement** (dist)
6. **Indiquer la commande de démarrage** : 'npm run start'
7. **Activer ou non l'autodéploiment** : en activant l'autodéploiement, à chaque push sur le repository, Render ira chercher le dernier commit afin de redéployer l'application. On peut également spécifier le commit précis que l'on souhaite déployer. 




# Sécurisation

## Analyse de la sécurité

### La DB

#### Risques

* Le premier risque que nous entrevoyons pour la db est l'**accès non autorisée**. Cela peut se produire si des personnes malveillantes parviennent à contourner les mécanismes d'authentification et d'autorisation, ou si des identifiants d'accès sont compromis. Un accès non autorisé peut permettre aux attaquants de voler, modifier ou supprimer des données sensibles, voire de prendre le contrôle complet de la base de données.
  * Probabilité : 6/10
  * Impact : 10/10

* **Fuites de données** : Les fuites de données peuvent survenir lorsque des informations sensibles stockées dans la base de données sont exposées à des personnes non autorisées. Cela peut se produire en raison de vulnérabilités de sécurité, d'erreurs de configuration, de failles dans les applications qui accèdent à la base de données, ou même d'actions malveillantes internes. Les fuites de données peuvent avoir un impact financier, juridique et sur la réputation de l'organisation.
  * Probabilité : 6/10
  * Impact : 9/10

* **Vulnérabilités logicielles** : Les bases de données utilisent des systèmes de gestion de bases de données (SGBD) qui peuvent contenir des vulnérabilités logicielles. Ces vulnérabilités peuvent être exploitées par des attaquants pour compromettre la sécurité de la base de données. Il est crucial de maintenir le SGBD à jour en appliquant les correctifs de sécurité et les mises à jour recommandés par le fournisseur. L'utilisation de versions obsolètes expose la base de données à des risques plus élevés.
  * Probabilité : 3/10
  * Impact : 7/10

#### Contre-mesures

* **Accès non autorisé ** :
  * Mettre en place une authentification forte, comme l'utilisation de mots de passe robustes: nous avons crée un utilisateur spécifiquement pour le serveur avec un mot de passe robuste. Cet utilisateur ne peut etre accédé qu'à partir de du serveur grace à la restriction sur l'adresse ip.
  * Gérer les privilèges d'accès de manière isolée, en accordant uniquement les droits nécessaires à chaque utilisateur ou à chaque rôle : l'utilisateur serveur ne peut effectuer que les opérations nécessaire pour le bon fonctionnement de l'application (SELECT, DELETE, UPDATE, INSERT). Cela se fait au moyen des privilèges que l'on 'grant' à l'utilisateur. 
  * Mettre en place des pare-feux pour restreindre l'accès à la base de données uniquement aux adresses IP autorisées : comme dit plus haut, il y'a une restriction d'adresse ip de l'utilisateur.

* **Fuites de données** : 
  * Chiffrer les données sensibles stockées dans la base de données pour qu'elles ne puissent pas être lues en cas de compromission : Nous avons comme intention de ne stocker que les hash des mots de passe utilisateurs. Cette mesure n'a pas été mis en place car nous n'avons pas implémenté de connexion utilisateur.
  * Appliquer les principes de minimisation des données en ne stockant que les informations nécessaires et en supprimant régulièrement les données obsolètes : dans notre base de données, seules les informations personnelles nécessaires à la commande, la production et l'envoi de produits sont présentes
  
* **Vulnérabilités logicielles** : 
  * Mettre à jour régulièrement le système de gestion de bases de données (SGBD) avec les derniers correctifs de sécurité et mises à jour fournies par le fabricant.
  * Surveiller les annonces de sécurité concernant le SGBD utilisé et appliquer rapidement les correctifs recommandés.
  * Effectuer des analyses de vulnérabilités régulières pour identifier les failles potentielles dans le SGBD et les applications qui y accèdent.

Dans notre cas,  notre DB est hébergée chez Google Cloud et c'est eux qui s'occupe des différentes mise à jour.

#### Suivi de la sécurisation

* Mettre en place des mécanismes de détection des intrusions pour détecter les activités suspectes ou les tentatives d'exploitation.
* Effectuer des tests de sécurité réguliers, tels que des tests de pénétration, pour identifier les vulnérabilités potentielles avant qu'elles ne soient exploitées par des attaquants.
* Surveiller activement les journaux d'activité pour détecter les tentatives d'accès non autorisées et les comportements suspects.


### Le serveur
[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité. Vous devriez au minimum aborder :

#### Risques

[Pour chaque élément, indiquez :

* quelles menaces risquent de l'impacter,
* avec quelle probabilité
* et quel impact de l'attaque qui résulterait de cette menace.
Classez ces menaces en fonction du risque.]

#### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place? Indiquez si vous l'avez implémentée ou non, et si oui : comment? Décrivez brièvement les configurations mises en place.]

#### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise? Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

### Le code
[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité. Vous devriez au minimum aborder :

#### Risques

[Pour chaque élément, indiquez :

* quelles menaces risquent de l'impacter,
* avec quelle probabilité
* et quel impact de l'attaque qui résulterait de cette menace.
Classez ces menaces en fonction du risque.]

#### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place? Indiquez si vous l'avez implémentée ou non, et si oui : comment? Décrivez brièvement les configurations mises en place.]

#### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise? Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]


## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application? Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ]

## Cadre légal

### Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

### Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]