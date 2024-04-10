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

Pour les test, nous avons utiliser jest qui est un outils très rapide à implémenter et à prendre en main. c'est Alex et Gaetan qui se sont concentrer sur leur créations. tandis que Yassa continuait à développer le site web.

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

Actuellement, nous nous concentrons sur la compréhension de Jest pour l'utiliser avec React, et nous avons déjà commencé à implémenter quelques tests unitaires. Nous en sommes pour le moment au début de leur mise en place, avec environ une quinzaine de tests développés, mais nous cherchons encore à rendre les tests dynamiques en lien avec la page que nous développons

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

Test API : [ici](https://app.getpostman.com/join-team?invite_code=a45363ad5c95534e175b3ff224c85228&target_code=a68773d9cbebfa7dfe0892bc9e1f89f7)


## 2.3 Tests end-to-end : Bilan 

L'objectif est de tester le fonctionnement du changement de page sur la bannière.

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant gaêtan

J'ai commencer par développer quelques testes pour ensuite tenter de rendre l'affichage de la page de test dynamique en fonction du code qui m'a pris du temps et sans réussite.

## 4.2 Etudiant 2 alex

Mes test fonctionne sans soucis, ces test m'ont permis de trouver une faille dans mon code que j'ai donc pu régler

## 4.3 Etudiant Yassa

Je me suis actuellement concentrer sur le reste du code de l'application et je ferais mes test plus tard

## 4.4 Etudiant 4

