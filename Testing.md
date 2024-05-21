# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

Dans notre projet, nous avons tenu à effectuer au minimum trois types de tests : des tests unitaires, des tests end-to-end et des tests API. Ces trois types de tests nous permettront de développer de nouvelles compétences et de nous familiariser avec des outils utilisés en entreprise, ce qui est essentiel à notre formation.

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan


Pour nous permettre d'effectuer des tests unitaires, nous avons utilisé Jest. Ces tests unitaires seront implémentés sur les fonctions utilisées par la page du panier du site, qui font appel à de nombreuses fonctions et qui sont les plus adaptées à être testées. Nous avons déjà commencé à implémenter quelques tests unitaires. Nous en sommes pour le moment au début de leur mise en place, avec environ une quinzaine de tests développés, mais nous cherchons encore à rendre les tests dynamiques en lien avec la page que nous développons. Nous avons pu développer une vingtaine de tests unitaires.

Voila le fichier de test ici : [ici](https://github.com/ywsq/Projet-Dev3/blob/main/web/src/Pannier.test.tsx)

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

Pour effectuer des tests API, nous avons décidé d'utiliser Postman, un outil performant et très connu pour son efficacité en matière d'automatisation et d'utilisation. Les premiers tests effectués visaient à vérifier la connectivité entre le site web et l'API, avant de tester si l'API répondait correctement avec les bonnes valeurs. Par exemple, nous vérifions qu'aucune valeur nulle n'a été ajoutée parmi les données utilisateur, ce qui pourrait signaler un problème dans le code. Malheureusement, environ 6 à 7 tests de différentes routes étaient périmés en raison de changements dans l'API et de la sécurisation (token) de celle-ci. Nous avons dû les simplifier pour qu'ils restent valides (mais le code des tests original est toujours en commentaire).

Invitation au groupe Postman pour voir nos test API : [ici](https://app.getpostman.com/join-team?invite_code=1d1f5eea1b38707996843fea929d27e6&target_code=e9f0db88c7a920bc0e99146805559b7c)


## 2.3 Tests end-to-end : Bilan 

Pour les tests end-to-end, nous avons utilisé Cypress, un framework JavaScript qui permet de tester un site en simulant le comportement humain. Ces tests sont très longs à développer, mais ils ont l'avantage de simuler le comportement humain. C'est pourquoi nous n'en avons développé que trois : un pour vérifier si notre barre de navigation du site menait bien au bon endroit, un second pour tester que le panier du client était bien sauvegardé dans la base de données lorsque la quantité d'un produit était modifiée, et enfin un dernier pour vérifier que le visuel de la page /product n'avait pas de problèmes avec l'activation du hover lorsque la souris était sur un produit.

Malheureusement, à la fin de ce projet, tous ces tests ne sont plus à jour en raison de la sécurisation du site (avec un token nécessaire pour visualiser le panier d'un client), des nombreux changements effectués, etc. Cependant, les concepts ont été acquis.

Voila le lien vers le fichier pour nos test end-to-end : [ici](https://github.com/ywsq/Projet-Dev3/tree/main/web/cypress/e2e)

# 3. Tests individuels (a priori pour US personnelles)

## 3.1 Etudiant gaêtan

J'ai commencé par développer quelques tests unitaires avant de laisser Alex les terminer, afin de me concentrer davantage sur les tests API avec Postman. Postman s'est avéré assez simple à prendre en main et très pratique à automatiser. Ensuite, je me suis attardé sur les tests end-to-end, qui comme nous l'entendons souvent, prennent du temps à être mis en place. Pour cela, j'ai utilisé Cypress et ai écrit trois tests pour tester trois logiques différentes : la barre de navigation, le panier et l'affichage des produits sur la page /products.

## 3.2 Etudiant 2 alex

Après le développement de la page panier, j'ai pu implémenter mes tests unitaires pour vérifier si mes fonctions de calcul du panier étaient correctes. Mes tests fonctionnent sans soucis. D'ailleurs, ces tests m'ont permis de trouver une faille dans mon code que j'ai donc pu corriger.

## 3.3 Etudiant Yassa

Après m'être plutôt consacré au développement du site, j'ai finalement implémenté quelques petits tests API avec Gaetan pour comprendre comment fonctionnait Postman et son environnement.



