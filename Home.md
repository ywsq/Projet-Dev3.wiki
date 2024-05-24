# Dev Web - Groupe [XX] - Projet [nom_projet]

## Membres du groupe

Nom | Pseudo Github | US personnelle décrite | US personelle implémentée 
--- | ------------- | ---------- | -------------- 
[gaetan carbonnelle] | [gaggaetan](https://github.com/gaggaetan) | [Lien US](https://github.com/users/ywsq/projects/1/views/1?pane=issue&itemId=56179319) | [Lien US](https://ephec.sharepoint.com/sites/enregistrement796/_layouts/15/stream.aspx?id=%2Fsites%2Fenregistrement796%2FDocuments%20partages%2FGeneral%2FRecordings%2FR%C3%A9union%20dans%20%C2%AB%C2%A0General%C2%A0%C2%BB%2D20240402%5F121623%2DEnregistrement%20de%20la%20r%C3%A9union%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Ef978158c%2Dcb9e%2D47c8%2D994e%2D74b00ea7df86) 
[Alex Laroy] | [4lex42](https://github.com/4lex42) | [Lien US](https://github.com/users/ywsq/projects/1/views/1?pane=issue&itemId=54268431) | [Lien US](https://ephec.sharepoint.com/sites/DEV3246/_layouts/15/stream.aspx?id=%2Fsites%2FDEV3246%2FDocuments%20partages%2FGeneral%2FRecordings%2FNouvelle%20r%C3%A9union%20de%20canal%2D20240402%5F133345%2DEnregistrement%20de%20la%20r%C3%A9union%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopiedShareExpTreatment%2Eview) 
[Yassa Wasiq] | [ywsq] | [Lien US] | [Lien US] 


## Description du projet

Le projet a été développé pour répondre aux besoins de notre client, propriétaire de Star Mobile. Actuellement, il possède 3 magasins spécialisés dans la vente en gros d'accessoires pour téléphones. Ils proposent une large gamme de produits, chargeurs, coques, écrans de protection, haut-parleurs, matériels de réparation, etc.
Ils sont fournisseur B2B et souhaitent s'ouvrir au digital en développant une interface web pour leur clients.
Notre client nous a exprimé son besoin d'un site web professionnel qui permettrait aux visiteurs potentiels de découvrir ses magasins et ses services via une recherche internet.
Le site web vise à offrir une vue d'ensemble claire et attrayante des services et des magasins en incluant:

- Localisation des magasins: des cartes interactives permettent aux visiteurs de trouver facilement les magasins.

- Catalogue produits: une section dédiée aux produits vendu par Star Mobile.

- Services proposés: Des détails sur les services disponibles.

En plus de servir d'une vitrine pour les visiteurs, le site inclus une fonctionnalité de connexion pour les clients autorisés. Après approbation par l'administrateur, les clients peuvent se connecter pour accéder à un portail d'achat.
Sur ce portail ils pourront:

- Parcourir le catalogue de produits: Voir le prix des produits disponibles à l'achat avec des descriptions détaillées.

- Passer des commandes: Commander des produits directement via le site.

Le but du projet est de créer une plateforme conviviale et efficace qui améliore la visibilité de Star Mobile et simplifie le processus d'achat pour ses clients professionels.

## Technologies choisies

### Backend
Le backend a été développé avec Node.js et Express qui fournit une API RESTful pour la gestion des données.

- Gestion des utilisateurs: CRUD (Create, Read, Update et Delete) pour les utilisateurs avec autorisés.

- Gestion des produits: CRUD pour les produits.

- Sécurité: Utilisation de JWT (JSON Web Token) pour sécuriser des endpoints de l'API.

### Frontend
Le frontend a été développé en React en utilisant JSX pour créer les composants et Tailwind CSS pour styliser les pages.

- Composants réutilisables: Les composants React permettent de mieux gérer le code en réutilisant du code.

- Routing: Mise en place de React Router pour la navigation entre les pages du site.

- Responsive: Tailwind CSS permet de rendre l'expérience utilisateur optimale sur différents formats d'écran.

### Base de données
La base de données MySQL a été gérée avec MySQL Workbench. Les principales tables qui structurent de la base de données:

- Table utilisateurs: Stockage des informations des utilisateurs.

- Table produits: Stockage des informations des produits incluant les descriptions et les prix.

- Table des commandes: Suivi des commandes passées par l'utilisateur.

Évidemment, il y a d'autres tables intermédiaires mais elles reposent principalement sur ces tables.

## Site du projet

[Accès au site du projet](https://dev3.l2-2.ephec-ti.be/)


## Liens vers les outils

* [Gestionnaire de tâches](https://github.com/users/ywsq/projects/1)
* [Gestionnaire de temps](https://github.com/users/ywsq/projects/1)
* [Fichier de suivi](https://url_to_fill)
* [Documentation de l'API](https://fastapi.tiangolo.com/)
* [Vidéo de présentation du projet final](https://url_to_fill)
* [Documentation React](https://react.dev/)
* ...

