# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

Pour héberger notre serveur, nous avons utiliser le VPS OVH que l'ephec nous met actuellement à disposition, cette solution est fonctionnelle niveau puissant et couts. cela reviendrait à environs 15 euro par mois ce qui est un coup très raisonnable pour notre client 
Le fait d'avoir le tout sur dans un data center certifie sa connectivité avec une infrastructure en cas de soucis,..

Une chose sur la quelle nous devons tout de même faire attention est de toujours garder une copie de ce qui se trouve sur notre VPS en cas de soucis de celui-ci.

## 2. Technique de déploiement

Pour déployer le tout, nous utilisons des docker pour pouvoir avoir plusieurs services qui tournes sur un seul serveur qui pourrait se connecter entre eux sans soucis. cela permet aussi de partager les ressources qui sont a notre disposition avec le VPS. 

## 3. Automatisation (CI/CD)

Nous avons tenter de commencer cela, mais sans succès malheureusement pour le moment.

