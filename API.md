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
Pour l'API, nous avons décider d'utiliser node.JS avec express pour faire les différentes routes qui apporteront les informations de la base de donné. Cette API aura une documentation faire avec Swagger qui nous permet de fortement faciliter la création d'une documentation pour notre API et d'en même temps la tester.

Pour la conception de API, nous aurons comme route de base API/.. Ensuite nous repartirons le tout en différentes sous chapitres du style API/client/.. API/commande/... .Pour finir, nous auront nos requtes finales du styles API/client/new?nom=..+....


## 2. Documentation de l'API
pas encore disponible en ligne


## 3. Outils utilisés pour développer et tester l'API 
Pour tester API, nous avons swagger qui nous permet de le faire de façon rapide et efficace