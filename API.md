### API

***

# Identification des ressources

Identifier les ressources que notre API doit exposer.

1.  Avis : les avis que les clients laissent sur le site. Les avis ont un id, font reference à un produit et comporte une description. Sur l'onglet avis, tous les avis sont automatiquement chargés et affichés. 

2.  Client : les différentes informations concernant les clients.  Ces informations comprennent, l'id du client, son nom, prenom, adresse, addresse email, adresse, numéro de téléphone ainsi que le hash de son mot de passe. 

3.  Catégorie : la catégorie des robes précise le type d'événement pour lequel le modèle est conçu. Une catégorie comporte un id, un nom et une description. 

4.  Collection : précise la collection à laquelle appartient le modèle. Les collections sont caractérisées par leur id, leur nom et une description

5.  Commandes : diverses informations sur les commandes. une commande comprend un id, fait référence à un client et un produit, comporte un statut et une date de commande.

6.  Contact : à préciser

7.  Mensurations : mensurations des clients. Elles colportent dès lors, un id, un client et différentes informations sur les mensurations du client.

8.  Photocreations : des photos de quelques modèles mis en avant sur la page d'accueil afin de données un aperçu aux visiteurs. Elles comportent un id, un url, une description et éventuellement le nom du modèle. 

9.  Photoevents : des photos d'événements durant lesquels les modèles ont été utilisés ou exposés. Elles comportent un id, un url et une description.

10.  Produits : concernent les différents modèles et autres services proposés par la marque. Un produit est caractérisé par son id, son nom, 1 à 4 photo si d'application, une catégorie, une collection, une description et un prix.

11.  status : il s'agit de l'état d'une commande (en production, en livraison, livré, etc.). Il comporte un id et un nom.





# Définition des endpoints

Pour chaque ressource, définir les endpoints qui permettent aux utilisateurs d'interagir avec cette ressource.

[Lien vers la liste des endpoints documentés](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/API.yml)

# Outils de test de  l'API

Outil : Postman

## Explications :

Postman est une plate-forme web très populaire utilisée pour développer et tester des API. Il offre de nombreux avantages, notamment la possibilité de collaborer efficacement sur un projet API. La fonctionnalité de collaboration permet à plusieurs développeurs de travailler ensemble sur une même API, ce qui favorise une création, une itération et un test plus rapides et plus efficaces.

Un autre avantage majeur de Postman est qu'il est gratuit, ce qui en fait un choix attrayant pour notre projet. Avec ses fonctionnalités avancées et sa facilité d'utilisation, il offre une solution bénéfique pour nos besoins sans nécessiter de frais supplémentaires.

## Exemple d'utilisation : 

![image](https://github.com/hmoulayez/Projet-Dev-III-G06-/assets/95857346/00ebba6a-7425-4fdb-8e29-43678f314e05)
