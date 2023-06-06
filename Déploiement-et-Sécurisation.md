# Déploiement

![Schéma infra](https://github.com/hmoulayez/Projet-Dev-III-G06-/assets/92788810/87ac5655-36e3-45db-ae02-b005ef505f1b)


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

#### Risques

* **Vulnérabilités logicielles** : Les serveurs web utilisent divers logiciels et frameworks qui peuvent contenir des vulnérabilités connues. Si ces vulnérabilités ne sont pas corrigées ou si le serveur n'est pas régulièrement mis à jour, il peut être exposé à des attaques.
  * Probabilité : 6/10
  * Impact : 7/10

* **Attaques par injection** : Les attaques par injection, telles que les attaques SQL ou les attaques par injection de code, sont courantes sur les serveurs web. Elles permettent aux attaquants d'exécuter du code malveillant ou de manipuler la base de données.
  * Probabilité : 5/10
  * Impact : 10/10

* **Accès non autorisé** : Les serveurs web peuvent être vulnérables à des attaques d'authentification, telles que les mots de passe faibles, les identifiants par défaut non modifiés ou les vulnérabilités dans les mécanismes d'authentification.
  * Probabilité : 2/10
  * Impact : 10/10

* **Déni de service (DDoS)** : Les attaques par déni de service visent à rendre le serveur web indisponible en submergeant le serveur avec un trafic excessif ou des requêtes malveillantes.
  * Probabilité : 5/10
  * Impact : 8/10

#### Contre-mesures

* **Vulnérabilités logicielles** :
  * Mettre à jour régulièrement tous les logiciels et frameworks utilisés sur le serveur.
  * Suivre les recommandations de sécurité des fournisseurs et appliquer les correctifs de sécurité rapidement.
  * Utiliser un système de gestion des vulnérabilités pour surveiller les vulnérabilités connues et prendre des mesures appropriées.

* **Attaques par injection** :
  * Utiliser des requêtes préparées ou des mécanismes d'ORM pour éviter les attaques SQL.
  * Appliquer une validation et une filtration rigoureuses des entrées utilisateur.
  

* **Accès non autorisé** :
  * Utiliser des mots de passe forts et uniques pour tous les comptes d'accès au serveur.
  * Mettre en œuvre des mécanismes d'authentification solides, tels que l'authentification à deux facteurs.

* **Déni de service (DDoS)** : 
  * Utiliser un pare-feu pour filtrer le trafic indésirable et bloquer les attaques DDoS.
  * Mettre en place des mécanismes de surveillance du trafic et de détection précoce des attaques DDoS.
  

#### Suivi de la sécurisation

* Utiliser des services de protection DDoS pour absorber et atténuer les attaques.
* Utiliser des outils de sécurité pour détecter les attaques par injection de code et les bloquer.

### Le code

#### Risques

* **Vulnérabilités de validation et de filtrage des entrées** : Ne pas valider ou filtrer correctement les entrées utilisateur peut permettre l'injection de code malveillant, comme les attaques par injection SQL.
  * Probabilité : 8/10
  * Impact : 9/10

* **Gestion incorrecte des sessions et de l'authentification** : Une mauvaise gestion des sessions peut permettre à un attaquant d'accéder à des comptes d'utilisateurs ou de voler des informations sensibles. L'absence de contrôles d'authentification solides peut permettre à des utilisateurs non autorisés d'accéder à des ressources ou des fonctionnalités réservées aux utilisateurs authentifiés.
  * Probabilité : 3/10
  * Impact : 9/10

* **Vulnérabilités de gestion des erreurs** : L'affichage d'informations sensibles ou de messages d'erreur détaillés peut aider un attaquant à identifier des points faibles dans l'application. Une gestion incorrecte des erreurs peut conduire à des fuites d'informations ou à une mauvaise manipulation des erreurs, facilitant ainsi les attaques.
  * Probabilité : 8/10
  * Impact : 7/10

* **Vulnérabilités de contrôle d'accès** : Des contrôles d'accès insuffisants ou mal configurés peuvent permettre à des utilisateurs non autorisés d'accéder à des ressources ou des fonctionnalités sensibles. L'absence de vérification des autorisations peut permettre à un utilisateur d'effectuer des actions qu'il ne devrait pas être autorisé à effectuer.
  * Probabilité : 3/10
  * Impact : 9/10

* **Exposition des données sensibles** : Stocker ou transmettre des données sensibles sans les protéger adéquatement peut entraîner des fuites d'informations ou des accès non autorisés. Le stockage inapproprié des mots de passe, des identifiants d'API ou d'autres informations sensibles peut permettre à un attaquant d'y accéder facilement.
  * Probabilité : 2/10
  * Impact : 8/10

#### Contre-mesures

* **Vulnérabilités de validation et de filtrage des entrées** :
  * Valider et filtrer toutes les entrées utilisateur, en utilisant des techniques telles que la validation côté client et côté serveur, l'échappement des caractères spéciaux, et l'utilisation de requêtes paramétrées pour les bases de données.
  * Utiliser des bibliothèques de validation de confiance pour faciliter la validation des données.

* **Gestion incorrecte des sessions et de l'authentification** :
  * Utiliser des protocoles d'authentification solides, tels que OAuth, JWT (JSON Web Tokens), ou l'authentification à deux facteurs.
  * Gérer les sessions de manière sécurisée, en utilisant des identifiants de session aléatoires et en les stockant de manière sécurisée, par exemple dans des cookies sécurisés ou des sessions gérées côté serveur.

* **Vulnérabilités de gestion des erreurs** :
  * Ne pas afficher d'informations sensibles ou de messages d'erreur détaillés aux utilisateurs.
  * Logger les erreurs de manière appropriée, sans exposer d'informations sensibles, et mettre en place des mécanismes de gestion des erreurs appropriés pour éviter les fuites d'informations.

* **Vulnérabilités de contrôle d'accès** :
  * Mettre en place un système de contrôle d'accès basé sur les rôles et les autorisations, en s'assurant que seuls les utilisateurs autorisés peuvent accéder aux ressources et aux fonctionnalités spécifiques.
  * Effectuer des vérifications d'autorisation à chaque fois qu'une action sensible est effectuée

* **Exposition des données sensibles** :
  * Chiffrer les données sensibles, en particulier lorsqu'elles sont stockées ou transmises.
  * Suivre les meilleures pratiques de sécurité pour le stockage des mots de passe, telles que le hachage des mots de passe avec des algorithmes forts et l'ajout d'un sel pour renforcer la sécurité.

De façon générale, nous avons implémenter peu, voire pas assez de politiques en matières de sécurité du code. Par exemple, les règles dans les formulaires ne sont pas assez strict afin d'obliger les utilisateurs en entrer le bon format. La gestion est parfois faites au niveau du serveur. Par ailleurs, nos messages d'erreurs sont assez succincts et ne risque pas de donner trop d'informations à un utilisateur mal intentionnée. 

#### Suivi de la sécurisation



## Validation de la sécurité

Nous avons  utilisé HostedScan pour tester les vulnérabilités de notre application. Le résumé des resultats est le suivant

![](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/TestSecu.JPG?raw=true)

## Cadre légal

### Contraintes légales

Les principales contraintes légales qui s'appliquent à notre application sont le RGPD et les obligations Légales pour les entreprises

#### RGPD

En Europe, l'une des contraintes les plus importantes est le RGPD (Règlement général sur la protection des données), qui a été adopté en 2016 et est appliqué depuis 2018. Le RGPD vise à réguler l'utilisation des données privées des utilisateurs sur les sites web et les services en ligne, et il s'applique aux sites européens ainsi qu'aux sites hors Europe ayant des clients européens.

Les trois principales règles du RGPD sont les suivantes :

Collecte de données : Les sites web sont autorisés à collecter uniquement les données personnelles nécessaires à leurs activités professionnelles.

Consentement de l'utilisateur : Les utilisateurs doivent être informés de la collecte de leurs données personnelles et doivent donner leur accord explicite à cette collecte.

Droit à l'oubli : Les sites web doivent mettre en place des mécanismes permettant aux utilisateurs de supprimer leurs données personnelles des bases de données en cas d'atteinte à leur vie privée.

Ainsi, le RGPD vise à protéger la vie privée des utilisateurs en réglementant la collecte et l'utilisation de leurs données personnelles, et il impose aux entreprises de respecter ces règles pour garantir la conformité avec la législation en vigueur.

#### Obligations Légales pour les entreprises

Lorsqu'un site web représente une entreprise, il est nécessaire d'inclure certaines informations essentielles :

Identification de l'entreprise : Le site web doit clairement indiquer le nom de l'entreprise afin d'identifier l'entité responsable du site.

Adresse géographique : L'adresse physique de l'entreprise doit être précisée sur le site web. Cela permet aux utilisateurs de savoir où l'entreprise est située.

Coordonnées de contact directes : Les informations de contact, telles que l'adresse e-mail, le numéro de téléphone ou le formulaire de contact, doivent être fournies pour permettre aux utilisateurs de contacter directement l'entreprise.

Numéro d'entreprise et numéro de TVA : Si l'entreprise est enregistrée, il est important d'indiquer son numéro d'entreprise et son numéro de TVA. Ces informations facilitent l'identification de l'entreprise et sont souvent requises dans le cadre de transactions commerciales.

En fournissant ces informations sur le site web de l'entreprise, celle-ci démontre sa transparence et sa conformité aux exigences légales. Cela aide également les utilisateurs à avoir une meilleure compréhension de l'entreprise et à établir une confiance accrue dans ses activités.

### Mise en œuvre de ces contraintes

#### RGPD

Pour respecter le RGPD, nous avons prévu de ne collecter que les données dont l'entreprise a besoin pour valider, produire et livrer une commande. Nous nous limitions donc au strict nécessaires de données pour les besoins.
L'utilisateur peut également supprimer ses données s'il ne trouve plus l'utilité que ses dernières restent en possession de l'entreprise.
Une page "politique de confidentialité" et une page "politique en matière de cookies" sont prévues dans le but d'informer les utilisateurs sur ce qu'il adviendrait de leurs données saisies sur le site. 

#### Obligations Légales pour les entreprises

Dans la page contact du site, il y'a déjà différents moyen de contacter l'entreprise (téléphone, mail, réseaux sociaux). Nous devons encore rajouter toutes les données propres à l'existence de l'entreprise telles que son numero d'entreprise, le numero TVA, l'adresses.

### Bilan de la sécurisation

D'après notre analyse, la sécurité mise en place est acceptable. Nus pensons que notre infrastructure est assez bien protégée. Toutes les communications entre elles se sont en https. Ce qui manque surtout, c'est la sécurité du code. Les bonnes pratiques pour la sécurité du code n'ont pas été souvent adoptées.