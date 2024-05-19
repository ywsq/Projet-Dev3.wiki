# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

Dans notre projet, nous avons remarquer qu'il faut protéger 2 infrastructures : la DB avec toutes ses information sensible et aussi le panel admin avec ses requetés SQL qui sont utiliser pour gérer les utilisateurs.

## 1.2 Risques

Pour la DB, Nous avons le risque que toutes nos informations personnelles de nos client et nos prix,.. soit diffusé
Pour les routes que l'admin est le seul à avoir accès, cela permettrait d'avoir accès à tout ce que l'administration peut faire (par exemple modifier les autorisation des clients)


## 1.3 Contre-mesures

Comme contre mesure pour la protection de la DB, nous avons fait en sorte que le lien entre le back end et celle ci se fait en locahost pour éviter que son accessibilité soit public.
Comme contre mesure pour les routes privé que seul l'admin peut avoir accès, nous utilisons des Token


## 1.4 Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? Quel est votre interprétation des résultats et quelles mesures ont alors été mises en place ?]

## 1.5 Diagramme de flux de données
![Schemas réseau project WEB](https://github.com/ywsq/Projet-Dev3/assets/104975033/9bc9b45f-d7d2-4788-a1b1-6b9a3bf42c0f)


# 2. Sécurisation

Nous avons une connexion avec des token pour se connecter à certaines page web
Le site est en https pour la confidentialité des données en ligne.
l'API se connecte à la DB en localhost

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]


# sécurité mise en place
* Dite en HTTPS
* Liason entre API et DB en locahost
* Utilisation token pour se connecter sur certaines pages
* cryptage des password dans la DB
* origine des requetés ne peuvent qu'être de la page web













