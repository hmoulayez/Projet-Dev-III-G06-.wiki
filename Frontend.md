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

|       | Bootstrap                                                      | Foundation                                                     |
|-------|----------------------------------------------------------------|---------------------------------------------------------------|
| Utilisation      | Large adoption dans le développement web, utilisé par de nombreux projets.   | Utilisé par des projets web populaires, mais avec une adoption moins répandue que Bootstrap. |
| Flexibilité      | Offre une grande flexibilité avec de nombreuses options de personnalisation.       | Propose également une flexibilité, mais avec un ensemble de fonctionnalités plus structuré. |
| Composants      | Dispose d'un large éventail de composants prêts à l'emploi.                   | Propose une variété de composants prêts à l'emploi avec un accent sur la modularité. |
| Responsivité     | Met l'accent sur la responsivité, offrant une mise en page réactive adaptée à tous les appareils.    | Met également l'accent sur la responsivité avec une approche similaire pour une expérience utilisateur cohérente sur différents appareils. |
| Documentation      | Bénéficie d'une documentation complète et bien organisée, avec une large communauté de soutien. | Dispose également d'une documentation complète, bien que la communauté de soutien puisse être légèrement moins importante que celle de Bootstrap. |
| Personnalisation     | Facilite la personnalisation grâce à de nombreuses options de personnalisation et à une large gamme de thèmes disponibles.    | Offre également des options de personnalisation, bien que l'accent soit mis sur une approche plus structurée. |
| Performances      | Réputé pour ses performances rapides et optimisées.        | Connu pour ses performances solides, mais peut nécessiter une optimisation supplémentaire dans certains cas. |
| Support des navigateurs      | Prise en charge complète des navigateurs modernes, y compris les versions mobiles.    | Prend également en charge les navigateurs modernes, mais peut nécessiter des ajustements supplémentaires pour une prise en charge complète des versions mobiles. |

Dans le tableau comparatif, Bootstrap se distingue par sa large adoption et sa popularité dans le développement web. Il offre une grande flexibilité avec de nombreuses options de personnalisation, ce qui vous permet de créer des interfaces personnalisées selon vos besoins spécifiques. Bootstrap dispose d'un vaste éventail de composants prêts à l'emploi, facilitant ainsi le développement rapide et efficace d'interfaces utilisateur attrayantes.

En ce qui concerne la responsivité, Bootstrap met l'accent sur la création de mises en page réactives qui s'adaptent à tous les appareils, offrant ainsi une expérience utilisateur cohérente sur différentes plateformes. La documentation de Bootstrap est complète et bien organisée, accompagnée d'une large communauté de soutien prête à aider et à partager des ressources utiles.

Bootstrap facilite également la personnalisation grâce à ses nombreuses options de personnalisation et à sa vaste collection de thèmes disponibles. En termes de performances, Bootstrap est réputé pour sa rapidité et son optimisation.

Enfin, Bootstrap assure une prise en charge complète des navigateurs modernes, y compris les versions mobiles, ce qui garantit une compatibilité étendue pour votre application ou votre site web.

Veuillez noter que cette comparaison met en avant les avantages de Bootstrap, mais il est important de choisir le framework qui convient le mieux à votre projet en fonction de vos besoins spéc

En conclusion, Bootstrap est un bon choix comme cadre pour les débutants et la création de sites Web simples mais réactifs. D'autre part, Foundation facilite la création de sites Web uniques et personnalisables mais peut être complexe pour les débutants.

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
* Le client remplit le formulaire de demande de devis et soumet la demande en cliquant sur le bouton "envoyer". Les données saisies par le client sont envoyées au backend via une requête HTTP POST.
* Le backend reçoit la demande de devis et la traite à travers les controllers. Pour rappel, les controllers sont responsables de la logique et de la gestion des données de l'application (authentification, droit, etc.).
* Les données de la demande de devis sont stockées dans la base de données pour traitement ultérieur. Les models représentent les données de l'application et gèrent leur stockage et leur récupération à partir de la base de données.
* Le backend envoie une réponse au client pour confirmer la réception de la demande de devis. Cette réponse est constituée d’une notification à l'écran et éventuellement un e-mail de confirmation envoyé à l'adresse e-mail fournie par le client. Au même moment, une notification est envoyée au gérant afin de prendre en charge le devis. 
