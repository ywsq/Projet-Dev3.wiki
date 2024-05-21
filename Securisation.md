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

Dans notre projet, nous avons remarqué que nous avions deux infrastructures à protéger de manière importante : la base de données avec toutes ses informations sensibles, et également le panneau d'administration avec ses requêtes SQL utilisées pour gérer les utilisateurs. Les deux infrastructures ont un point commun, qui est la sécurisation de l'API.

## 1.2 Risques

Pour la base de données, nous devons prendre en compte le risque potentiel de fuite de toutes les informations personnelles de nos clients ainsi que nos prix, etc. Une perte de ces informations serait catastrophique pour notre client.

Certaines routes de l'API permettent de modifier beaucoup trop de choses depuis le panel d'administration, normalemnt seul l'administrateur est censé y avoir accès (on peut par exemple y modifier les autorisations des clients, ajouter une nouvelle commande, client,..).


## 1.3 Contre-mesures

Comme contre-mesure pour mieux gérer l'accessibilité à la base de données, nous la faisons communiquer en local avec l'API. Du point de vue de l'API, afin d'éviter que tout le monde puisse avoir accès à toutes les requêtes, de nombreuses requêtes nécessitent un jeton d'accès obtenu une fois connecté. De plus, les requêtes auxquelles seul l'administrateur est censé avoir accès vérifient que le jeton appartient bien à celui-ci.


## 1.5 Diagramme de flux de données
![Schemas réseau project WEB](https://github.com/ywsq/Projet-Dev3/assets/104975033/9bc9b45f-d7d2-4788-a1b1-6b9a3bf42c0f)


# 2. Sécurisation

En termes de sécurisation du site, nous avons également utilisé HTTPS pour chiffrer nos mots de passe de bout en bout. Nous avons crypté les mots de passe dans la base de données afin de prévenir leur fuite en cas de violation de la base de données. De plus, nous avons configuré l'API pour n'accepter que les requêtes provenant du domaine du site web, afin d'éviter que des requêtes puissent être lancées directement vers l'API.

# 2.1 injection SQL page /login

Nous avons également voulu nous protéger contre les injections SQL sur notre page /login. Pour cela, nous avons d'abord remarqué que le mot de passe complété par l'utilisateur n'était pas directement envoyé à la base de données, mais plutôt comparé avec bcrypt.compare() au mot de passe récupéré de la base de données, ce qui empêche les injections SQL de ce côté-là. Cependant, pour récupérer le mot de passe crypté de l'utilisateur, nous le cherchions dans la base de données par rapport à l'email fourni. Dans ce cas, nous devions donc vérifier que l'email fourni par l'utilisateur n'était pas une injection SQL et que c'était bien un email valide. Pour ce faire, nous avons utilisé une expression régulière (regex) qui vérifie la validité de la forme de l'email donné.

# 3. Validation de la sécurité

Avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe?

Oui, nous avons eu Pierre-louis (un élevé de 2eme) qui à tente lors de quelques temps de midi à s'amuser à tente de trouver de faille dans l'accès de ressource, il a heureusement pas pu y arriver grâce à nos protection mise en place mais il nous à tout de même aider à avoir une vue plus neuve sur la sécurisation de API et de ses vulnérabilités possible que nous avons ensuite patché.

Nous avons aussi tester la capacité de charge de notre site avec locust.io mais on en parle dans la partie 9.1 autres


# 4. Cadre légal

## 4.1 Contraintes légales

Dans notre projet qui est un site vitrine et d'achat en ligne, le cadre légal est très important et peut vitre être complique à comprendre. Ces contraintes vont surtout sur dérouler dans la partie commande, livraison, tiquait de commande, N° d'entreprise,.. .Mais heureusement, nous n'avons pas du nous soucies de cela car cela consterne la partie du site web que nous n'avons pas développé, la partie commande, payement, livraison,..


# 5. Bilan et Limites

En bilan de la sécurisation de notre site, nous dirions qu'actuellement, nous sommes protégés contre la plupart des attaques génériques. Cependant, après des recherches approfondies dans le site web et son code, il est probable que l'on trouverait encore quelques failles bien connue du publique. Ceci est en partie dû à notre capacité à analyser notre code avec un regard critique envers la sécurité, ce qui est arrivé très tard dans le projet (Semaine 8/9) du aux cours qui nous ont sensibilisés à cela et appris comment nous protéger en même temps. Dans les limites de notre site, nous n'avons par exemple actuellement aucune solution à une attaque par déni de service distribué (DDoS) sur notre site web.


# Sécurité mise en place
* Site en HTTPS
* Liason entre API et DB en locahost (DB pas joignable ne ligne)
* Utilisation token pour se connecter sur certaines pages
* Cryptage des password dans la DB
* L'origine des requetés ne peuvent qu'être de la page web elle même ce qui évité des requetés vers API directe.
* injection SQL dans la page /login à été sécurisé











