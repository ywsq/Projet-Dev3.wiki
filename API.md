# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API
Pour l'API, nous avons décidé d'utiliser Node.js avec Express pour créer les différentes routes qui fourniront les informations de la base de données. Nous avons opté pour Express en raison de sa syntaxe minimale et très flexible, ainsi que de sa popularité dans le monde professionnel, ce qui est un point important pour nous.

Concernant la conception de l'API, nous aurons une route de base `/api/..`. Ensuite, nous organiserons les différentes routes en trois catégories : premièrement, celles auxquelles tout le monde doit avoir accès pour afficher les produits vitrine (`/api/article`) et pour se connecter à notre compte (`/api/client`). Deuxièmement, les requêtes auxquelles seul un client connecté peut accéder, par exemple pour interagir avec son panier (`/api/cart`) ou ses commandes (`/api/order`). Enfin, nous avons les routes destinées à l'administration, auxquelles seul l'administrateur a accès (`/api/admin/manage-orders` & `/api/admin/manage-accounts`).


## 2. Documentation de l'API

"Pour documenter notre API, nous utiliserons Swagger, qui permet de créer automatiquement une page regroupant toutes les routes disponibles dans l'API et d'y inscrire leur documentation.

Voici le lien pour s'y connecter : [ici](http://dev3.l2-2.ephec-ti.be:8080/api-docs/)


## 3. Outils utilisés pour développer et tester l'API 
Pour tester notre API, nous utiliserons Postman pour automatiser les tests, ce qui nous permettra d'effectuer des tests API de manière rapide et efficace. Nous en parlerons également plus en détail dans la section sur les tests.