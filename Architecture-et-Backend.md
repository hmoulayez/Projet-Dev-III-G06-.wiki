# Architecture

![](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/Architecture.jpg)

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

[ Toute information technique utile au projet.]

[ Pour rappel :

* Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent. Le schéma est clair et légendé.
* Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent.
* Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.
]

# Backend

Node.JS

1. Justification du choix

Pour le backend nous avons choisi Node JS pour plusieurs raisons.
Premièrement car Node JS permet de travailler un language de programmation connu de tous à savoir Javascript qui est normalement utilisé pour la création d'application au niveau frontend. Nous aurions pu prendre Fast API qui lui utiliissait Python comme language mais Node JS est plus avantageux car plus rapide que Fast API dû au fait du moteur V8 de google sur lequel il est construit. Node JS possède une communauté plus importante car utilisée depuis plus longtemps ce qui donne accès à un plus grand nombre de modules et de packages.

2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

![](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/UML.jpg)
[Diagramme de classes] [Explication textuelle du diagramme de classes]


4. Fonctionnement

[Explication du fonctionnement du backend. Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données

MySQL

1. Justification du choix

Pour la basse de donné nous avons choisi MySQL pour avoir une base de donné relationnel car dans nos donnés on a besoin de faire des relations pour le bon fonctionnement du site ( par exemple la relation entre chaque commande et le client qui passe commande).
De plus MySQL est facile d’utilisation et pour un petit site web de vente de robe il est bien adapté pour la taille de la base à donner du site. MySQL est aussi open source et donc gratuit donc pour la taille de l’entreprise et le budget du client. MySQL offre aussi une sécurité des donnés ce qui est important car des donnés sur les clients seront stockés comme l’adresse, le numéro et les mensurations. Et MySQL est très flexible car compatible avec plusieurs languages de programmation tel que java, python, PHP et etc. Ce qui fait que MySQL est un excellent choit pour cette situation.

2. Diagrammes

[Schémas EA / Relationnel de la DB] [Texte expliquant les diagrammes et justifiant les choix de conception]

[Architecture DB](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/wiki_images/Architecture_de_la_DB.pdf)