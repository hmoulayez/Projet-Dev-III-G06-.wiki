# Frontend

**Vue.JS**

## 1. Justification du choix du framework JS

Vue.js                                              | ReactJs
---------------------------------- | ----------------------------------
 La simplicité et l’aspect optimal de la technologie | 
 Les applications Vue sont extrêmement légères       |     
 Moins de temps de développement                     | 
 Intégration facile
une communication bidirectionnelle qui accélère la gestion des blocs HTML |

Nous avons décidé d'utiliser Vue.js car il est de plus en plus populaire parmi les développeurs web pour sa facilité d'utilisation et sa flexibilité.

Ensuite, Vue.js est basé sur le javascript comme Node.js que nous utilisons pour le backend. Vue.js est un des frameworks JavaScript les plus faciles à apprendre en raison de sa simplicité, il dispose aussi d'une documentation complète et bien organisée.

Par après, Vue.js est réputé pour offrir de bonnes performances, la version 3 de Vue.js a été conçue pour être plus légère et plus rapide. Par exemple: Vue utilise la technique Virtual DOM (DOM virtuel) pour minimiser les mises à jour du DOM réel. Vue.js offre également des outils de développement et de débogage avancés, ce qui facilite l'identification et la résolution des problèmes de performance.

## 2. Justification du choix pour la mise en œuvre du CSS (Framework?)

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

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]