# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs
* Administrateur : il est désigné pour avoir un contrôle sur les différents produits, clients, requêtes. C'est lui qui décide quel contenu ajouter, il surveille aussi l'activité des commandes et des clients.

* Client connecté : c'est un utilisateur qui s'est inscrit sur le site et a créé un compte. Ce type d'utilisateur a généralement plus de droits d'accès que les visiteurs. Par exemple, ils peuvent avoir accès à des fonctionnalités spécifiques telles que la possibilité de passer des commandes, voir le prix des produits, etc.

* Visiteur: Les visiteurs sont des utilisateurs qui visitent le site sans se connecter. Ils peuvent voir le contenu public du site, mais ils n'ont pas accès à toutes les fonctionnalités. Par exemple, ils ne peuvent pas être en mesure de passer des commandes et de voir les prix. Cependant, ils peuvent parcourir les produits, lire leur descriptions et obtenir des informations générales du site.

# 2. EPICs

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)_

- Affichage des produits : Les utilisateurs doivent pouvoir voir une sélection de produits avec des images, des descriptions et des prix. Cette fonctionnalité garantit une expérience utilisateur immersive et informative, favorisant ainsi la découverte et l'achat de produits sur le site de vente en ligne.
  - Un utilisateur connecter doit voir le prix et la quantité minimum qu'il doit acheter par produit.
  - Avoir une image de chacun des produits qui est visuellement sobre et va bien sur la tonalité du site
  - Qn peut cliquer sur un produit pour avoir plus d'informations (description) sur celui-ci. Sur cette page, les clients connecter peuvent l'ajouter au panier.


- Panier d'achat : Les utilisateurs accepter par le vendeur doivent pouvoir ajouter des produits à leur panier et voir un résumé de leur sélection. Cette fonctionnalité facilite le processus d'achat en ligne en offrant aux utilisateurs un moyen pratique de gérer leurs achats avant de passer à la caisse.
  - Seul les utilisateurs connecter peuvent avoir un panier
  - Le client peut aller sur son panier d'achat, ou il peut supprimer les produits, augmenter la quantité
  - Le client peut lancer le virement facilement

- Processus de paiement : Les utilisateurs doivent pouvoir passer par un processus de paiement fluide et sécurisé pour finaliser leurs achats. Ce processus vise à optimiser l'expérience d'achat en ligne en réduisant les frictions et en inspirant confiance aux utilisateurs quant à la sécurité de leurs transactions.
  - on proposer au client de payer de différentes manières (à voir avec le propriétaire ce qu'il veut)
  - Un mail leur est envoyer avec ce qu'ils on commander et la confirmation de payement


- Gestion du compte utilisateur : Les utilisateurs doivent pouvoir créer un compte, se connecter, gérer leurs informations personnelles et suivre l'état de leurs commandes. Cette fonctionnalité améliore l'expérience utilisateur en offrant un moyen centralisé pour gérer les interactions avec le site et les informations personnelles, renforçant ainsi la confiance et la fidélité des utilisateurs.
  - Lors de la création d'un compte, il doit etre accepter par le propriétaire pour qu'il puisse acheter sur le site
  - Une personne lambda qui va sur le site peut voir les produits mais pas le prix
  - Il y a un bouton pour se connecter à son compte sur la page d'accueil
  - Une fois connecter, on peut se déconnecter avec un bouton au meme endroit que le boutton de connexion de base
  - l'utilisateur peut se créer un compte en remplissant un formulaire ou bien il peut le faire via google

- Affichage admin : lorsque le propriétaire se connecte à son compte il peut voir un onglet suplémentaire avec toutes les commandes et leurs détails
  - On peut y voir la liste de commandes (ID, Nom de l'acheteur, date d'achat, prix total..) s'il clique dessus, il peut voir tout les articles commander (quantité, prix, nom/ID article)

# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

    Affichage des produits :
        
- En tant qu'utilisateur, je veux pouvoir parcourir les produits sur la page d'accueil afin de découvrir les dernières offres. (11)
        
- En tant qu'utilisateur, je veux voir des images de haute qualité des produits avec des descriptions claires pour prendre des décisions d'achat éclairées. (9)
        
- En tant qu'utilisateur, je veux pouvoir trier les produits par catégorie pour trouver plus facilement ce que je recherche. (10)

    Panier d'achat :
       
- En tant qu'utilisateur, je veux pouvoir ajouter des produits à mon panier en un seul clic depuis la page de détail du produit. (7)
        
- En tant qu'utilisateur, je veux pouvoir voir un résumé de mon panier avec le nombre total d'articles et le montant total avant de passer à la caisse. (12)
       
- En tant qu'utilisateur, je veux pouvoir supprimer des articles de mon panier ou modifier les quantités avant de finaliser ma commande. (8)

    Processus de paiement :
        
- En tant qu'utilisateur, je veux pouvoir choisir parmi différentes options de paiement sécurisées, telles que carte de crédit, PayPal, ou virement bancaire. (2)
        
- En tant qu'utilisateur, je veux recevoir une confirmation de commande avec un numéro de suivi une fois mon paiement accepté. (4)
        
- En tant qu'utilisateur, je veux pouvoir revenir en arrière à tout moment pendant le processus de paiement pour modifier mes informations ou ma sélection d'articles. (5)

    Gestion du compte utilisateur :
        
- En tant qu'utilisateur, je veux pouvoir créer un compte en fournissant mon nom, mon adresse e-mail et un mot de passe sécurisé. (1)
        
- En tant qu'utilisateur, je veux pouvoir me connecter à mon compte pour accéder à mon historique de commandes et mettre à jour mes informations personnelles. (6)
        
- En tant qu'utilisateur, je veux recevoir des notifications par e-mail sur l'état de mes commandes, telles que la confirmation de commande, l'expédition et la livraison. (3)

     Affichage admin : 
- En tant que propriétaire, je veux pouvoir me connecter à mon compte administrateur afin d'accéder à un onglet supplémentaire contenant la liste complète des commandes avec leurs détails, tels que l'identifiant de la commande, le nom de l'acheteur, la date d'achat et le prix total.

- En tant que propriétaire, une fois connecté à mon compte administrateur, je souhaite pouvoir visualiser la liste des commandes disponibles. Cette liste doit comprendre des informations telles que l'identifiant de la commande, le nom de l'acheteur, la date d'achat et le prix total. De plus, je veux avoir la possibilité de cliquer sur une commande spécifique pour en voir les détails.

- En tant que propriétaire, lorsque je clique sur une commande spécifique dans la liste des commandes disponibles, je veux être en mesure de voir tous les articles associés à cette commande, y compris leur quantité, leur prix et leur nom ou identifiant. Cette fonctionnalité me permettra d'avoir une vue détaillée de chaque commande et des produits achetés par les clients.


Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté