# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

## Tests unitaires : Bilan

[A indiquer :

* le nombre de test,
* le code coverage
* la méthodologie pour le choix des valeurs d'input,
* les tableaux input/output utilisés pour construire les tests
* si possible la couverture des tests concernés.
* Le lien vers le code des tests en question
* si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests. ]

## Tests d'intégration : Bilan

4 tests : 

- Le premier vérifie si la réponse de l'API renvoie un code de statut HTTP 200 .
- Le deuxième vérifie si le contenu de la réponse renvoyée par l'API contient le mot "motdepasse".
- Le troisième si la réponse renvoyée par l'API est un tableau JSON qui représente une liste de clients. 
- Le dernier vérifie si chaque objet client dans le tableau de la réponse renvoyée par l'API a les propriétés avec les types de données attendus :
   - L'identifiant (id) doit être de type "number".
   - Le nom doit être de type "string".
   - Le prénom  doit être de type "string".
   - L'adresse doit être nulle (null).
   - L'email doit être de type "string".
   - Le mot de passe doit être de type "string".

![image](https://github.com/hmoulayez/Projet-Dev-III-G06-/assets/95857346/77916431-e4a2-4dbd-8378-9bfd4b767a65)


## Tests end-to-end : Bilan

[Idem]

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Jérôme Verkyndt

La réalisation de ce teste unitaire avec jest était dur car il permet de fair des tests unitaires avec vue mais la version deux et dans notre projet nous utilisons la version trois. Ce qui fait que j'ai d'eu créer un autre répertoire avec vue.js 2 comme dépendance pour le tester. Donc pas pratique.

![testUnit](https://github.com/hmoulayez/Projet-Dev-III-G06-/assets/92804246/7333d45c-2607-4634-954a-066378d9330a)

Le premier vérifie que le formulaire est correctement rendu. 
Le deuxième vérifie si les modèles de robe son bien appelé et chargées. 
Le troisième vérifie si les donnés du formulaire sont bien envoyés lors de la soumission du formulaire. 

## Etudiant 2

## Etudiant 3

## Etudiant 4