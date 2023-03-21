# Frontend

**Vue.JS**

## 1. Justification du choix du framework JS

Vue.js                                              | React js
---------------------------------- | ----------------------------------
 La simplicité et l’aspect optimal de la technologie | Une courbe d’apprentissage ardue
 Les applications Vue sont extrêmement légères       | Le code à écrire est très court   
 Moins de temps de développement                     | il se met à jour plus rapidement
 Intégration facile                                  |  Compatibilité avec les versions précédentes
une communication bidirectionnelle qui accélère la gestion des blocs HTML | Croissance accélérée


Nous avons décidé d'utiliser Vue.js car il est de plus en plus populaire parmi les développeurs web pour sa facilité d'utilisation et sa flexibilité.

Ensuite, Vue.js est basé sur le javascript comme Node.js que nous utilisons pour le backend. Vue.js est un des frameworks JavaScript les plus faciles à apprendre en raison de sa simplicité, il dispose aussi d'une documentation complète et bien organisée.

Par après, Vue.js est réputé pour offrir de bonnes performances, la version 3 de Vue.js a été conçue pour être plus légère et plus rapide


## 2. Justification du choix pour la mise en œuvre du CSS (Framework?)

![](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/Capture%20d%E2%80%99%C3%A9cran%202023-03-21%20223905.png)

Vue.js est un framework basé sur JS qui reprend les principes du HTML et du **CSS**.

Vue.js peut être utilisé en combinaison avec des bibliothèques CSS populaires telles que Bootstrap, Materialize, Tailwind CSS, etc. Cela permet aux développeurs de profiter des avantages des bibliothèques CSS tout en utilisant les composants Vue.js pour créer des interfaces utilisateur interactives et réactives.

## 3. Organisation du code

* assets : Ce dossier contient des ressources statiques, telles que des images, des icônes et des fichiers de style.

* components : Ce dossier contient des composants Vue réutilisables. Chaque composant est composé de trois fichiers : un fichier HTML (avec l'extension .vue), un fichier de style et un fichier JavaScript.

* router : Ce dossier contient le code de routage pour l'application Vue. Il définit les routes pour chaque vue et gère la navigation de page en page.

* store : Ce dossier contient le code de gestion de l'état global de l'application. Il utilise Vuex, qui est la bibliothèque de gestion d'état officielle de Vue.

* views : Ce dossier contient les vues de l'application. Chaque vue correspond à une page et est composée d'un ou plusieurs composants.

* App.vue : C'est le composant racine de l'application Vue. Il contient la structure de base de la page, comme l'en-tête et le pied de page.

* main.js : C'est le point d'entrée de l'application Vue. Il initialise l'application et charge les dépendances nécessaires.

* .env : Ce fichier contient les variables d'environnement pour l'application, telles que les clés d'API.

* package.json : Ce fichier définit les dépendances de l'application et les scripts npm pour exécuter des tâches telles que le lancement de l'application ou la construction pour la production.

_Ceci est une structure générique qui sera adaptée en fonction de nos besoins_

## 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

## 5. Fonctionnement
Description du déroulement d'une demande de devis :

* Le client accède à l'interface utilisateur de l'application web via le navigateur web. L'interface utilisateur est constituée de plusieurs vues (views) qui permettent au client de naviguer et d'interagir avec l'application. 
* Le client navigue à travers les vues de l'application pour trouver la section dédiée aux demandes de devis. Cette section contient un formulaire qui permet au client de saisir les informations de base pour la demande de devis.
* Le client remplit le formulaire de demande de devis et soumet la demande en cliquant sur le bouton "envoyer". Les données saisies par le client sont envoyées à l'application backend via une requête HTTP POST.
* L'application backend reçoit la demande de devis et la traite à travers les controllers. Pour rappel, les controllers sont responsables de la logique et de la gestion des données de l'application (authentification, droit, etc.).
* Les données de la demande de devis sont stockées dans la base de données pour traitement ultérieur. Les models représentent les données de l'application et gèrent leur stockage et leur récupération à partir de la base de données.
* Le backend envoie une réponse au client pour confirmer la réception de la demande de devis. Cette réponse est constituée d’une notification à l'écran et éventuellement un e-mail de confirmation envoyé à l'adresse e-mail fournie par le client. Au même moment, une notification est envoyée au gérant afin de prendre en charge le devis. 
