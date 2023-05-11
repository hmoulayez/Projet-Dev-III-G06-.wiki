### API

***

# Identification des ressources

Identifier les ressources que notre API doit exposer.

* Avis : les avis que les clients laissent sur le site. Les avis ont un id, font reference à un produit et comporte une description. Sur l'onglet avis, tous les avis sont automatiquement chargés et affichés. 
* Client : les différentes informations concernant les clients.  Ces informations comprennent, l'id du client, son nom, prenom, adresse, addresse email, adresse, numéro de téléphone ainsi que le hash de son mot de passe. 
* Catégorie : la catégorie des robes précise le type d'événement pour lequel le modèle est conçu. Une catégorie comporte un id, un nom et une description. 
* Collection : précise la collection à laquelle appartient le modèle. Les collections sont caractérisées par leur id, leur nom et une description
* Commandes : diverses informations sur les commandes. une commande comprend un id, fait référence à un client et un produit, comporte un statut et une date de commande.
* Contact : à préciser
* Mensurations : mensurations des clients. Elles colportent dès lors, un id, un client et différentes informations sur les mensurations du client.
* Photocreations : des photos de quelques modèles mis en avant sur la page d'accueil afin de données un aperçu aux visiteurs. Elles comportent un id, un url, une description et éventuellement le nom du modèle. 
* Photoevents : des photos d'événements durant lesquels les modèles ont été utilisés ou exposés. Elles comportent un id, un url et une description.
* Produits : concernent les différents modèles et autres services proposés par la marque. Un produit est caractérisé par son id, son nom, 1 à 4 photo si d'application, une catégorie, une collection, une description et un prix
* status : il s'agit de l'état d'une commande (en production, en livraison, livré, etc.). Il comporte un id et un nom.





# Définition des endpoints

Pour chaque ressource, définir les endpoints qui permettent aux utilisateurs d'interagir avec cette ressource.

[Lien vers la liste des endpoints documentés](https://github.com/hmoulayez/Projet-Dev-III-G06-/blob/main/API.yml)

