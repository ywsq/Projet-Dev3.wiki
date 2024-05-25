# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```



# 1. Backend

## 1.1 Organisation du code

Nous avons des routes prévue sur le serveur nodeJS ces route vont avoir à chaque fois leur propre requête dans la DB. (il peut y avoir des paramètres dans les requêtes) Le serveur renvois au frontend les données qu'il va mettre en forme.

Le backend de notre application est structuré de manière à séparer les responsabilités. Nous avons configuré plusieurs routes sur le serveur Node.js. Chaque route est associée à des requêtes spécifiques vers la base de données. Le serveur récupère les données depuis la base de données MySQL et les renvoie sous forme de JSON.

## 1.2 Diagramme de classes UML

![image](https://github.com/ywsq/Projet-Dev3/assets/147057159/d899018f-94d0-4714-b47c-dc581fb60ac0)

Le diagramme montre l'ensemble du backend qui est implémenté en Node.js:

### 1. Fichier principal
Le fichier principal est API/app.js, ce fichier est le point d'entrée principal de l'application web. Il importe et utilise plusieurs fichiers pour configurer et démarrer le serveur.

### 2. Les différents modules importés par API/app.js:

- DataBaseConnection: Il gère la connexion à la base de données pour établir et maintenir la connexion avec la base de données.

- adminManageAccountAPI: il contient les routes et la logique pour la gestion des comptes admins.

- adminManageOrderAPI: il contient les routes et la logique pour la gestion des commandes.

- articleAPI: il contient les routes et la logique pour les articles.

- authentificateJWT: c'est le middleware pour authentifier les requêtes en utilisant JWT.

- bodyPaser: c'est le middleware pour analyser les corps de requêtes http.

- cartAPI: il contient les routes et la logique pour la gestion du panier.

- clientAPI: il contient les routes et la logique pour les utilisateurs.

- express: c'est le framework utilisé pour créer le serveur et gérer les routes.

- orderAPI: il contient les routes et la logique pour la gestion des commandes.

- swaggerAutogen, swaggerDoc, swaggerJson, swaggerUI: c'est les modules liés à swagger, ils sont utilisés pour créer la documentation de l'API.

### 3. Fichiers de routes
Les fichiers de routes sont utilisés pour différentes fonctionnalités du site web. Par exemple, routes/API-order.js permet de contenir toutes les routes pour les opérations liées aux commandes.

### 4. Les middlewares et outils: 

- middlewares/authentificateJWT.js: c'est le middleware pour vérifier les JWT dans les requêtes entrantes. 

- swagger-ui-express/index.js: il permet d'avoir une interface pour voir et interagir avec la documentation de l'API.

- swagger-autogen/swagger-autogen.d.ts: il permet de générer automatiquement la documentation de l'API à partir des routes.

### 5. Les fichiers de configuration swagger:

- API/swagger-output.json: c'est le fichier d'output généré par swagger et il contient la documentation swagger.

- API/swagger.js: c'est la configuration et l'initialisation de swagger.

### 6. autres fichiers:

- DataBaseConnection/connection.js: il contient les détails de connexion et la logique pour se connecter à la base de données.

- body-parser/index.js: c'est la configuration du middleware body-parser.


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

![Untitled](https://github.com/ywsq/Projet-Dev3/assets/147057159/cab5e318-dacb-4f04-90eb-915763347e36)

Il y a 12 tables dans la base de données:

- tb_orders: contient les informations des commandes passées par les clients.

- tb_articles: contient les informations détaillées sur les articles.

- tb_clients: contient les informations des clients.

- tb_Login: contient les informations de connexion des utilisateurs.

- tb_country: contient les informations sur les pays.

- tb_brands: contient les informations sur les marques de produits.

- tb_category: contient les informations sur les catégories d'articles.

- tb_clients_accept: indique si un client a été accepté par l'admin.

- tb_image_article: contient les images des articles.

- tb_cart_client_link: elle lie les clients et leur panier.

- tb_article_order_link: elle lie les articles et les commandes, elle permet de montrer les articles inclus dans chaque commande.

- tb_shopping_cart_article: elle lie les articles au panier d'achat, elle permet d'indiquer quels articles sont dans quels paniers.

### Justification de conception

Cette structure permet de normaliser les données pour éviter la redondance. Par exemple, les informations sur les articles, les marques et les catégories sont stockées dans des tables séparées. Également, les identifiants comme ID_Client permettent de faire des liens entre les tables pour faciliter les jointures SQL pour récupérer des informations.
Les tables comme tb_shopping_cart_article et tb_article_order_link permettent de gérer les relations many-to-many entre les commandes et les articles et aussi entre les paniers et les articles. Le choix d'une table tb_Login est utilisée pour gérer les informations d'authentification et les rôles des utilisateurs (client et admin), cela permet de gérer les accès. On a choisi de concevoir la base de données sous cette structure pour gérer efficacement les informations des clients, des commandes et des paniers.

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

L'application fonctionne en suivant un modèle client-serveur. Les utilisateurs interagissent avec le frontend via une interface utilisateur développée en React. Les requêtes utilisateurs sont envoyées au backend, où elles sont traitées par le serveur Node.js. Le serveur communique avec la base de données MySQL pour effectuer les opérations et renvoyer les résultats au frontend.

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

Le code frontend est structuré de manière a être flexible. Les composants React peuvent être réutilisés et chaque composant est responsable d'une partie spécifique de l'interface utilisateur. Les styles sont appliqués à l'aide de Tailwind CSS.
Concernant les composants React, ils sont placés dans leur propre fichier pour une meilleure organisation. Également, la possibilité de naviguer à travers les sites est possible grâce à React Router.

## 3.2 Apparence

Pour donner une idée de l'apparence, voici quelques captures d'écran du site web:

![Capture d'écran 2024-05-25 150423](https://github.com/ywsq/Projet-Dev3/assets/147057159/b0496d8a-a3d1-4e8e-9f84-3a3a4360043c)

![Capture d'écran 2024-05-25 150501](https://github.com/ywsq/Projet-Dev3/assets/147057159/74f90529-2656-423d-b688-e9ad687c440e)

![Capture d'écran 2024-05-25 150454](https://github.com/ywsq/Projet-Dev3/assets/147057159/f1a708a6-22fc-4353-b3f5-5dc3f0df7cef)

![Capture d'écran 2024-05-25 150512](https://github.com/ywsq/Projet-Dev3/assets/147057159/ab00ede5-b168-4723-9719-3223043e6648)

![Capture d'écran 2024-05-25 150535](https://github.com/ywsq/Projet-Dev3/assets/147057159/90050f5e-1164-41f6-af50-a70f3b517a5b)
