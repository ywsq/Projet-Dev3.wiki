# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

node.js avec express


## 1.1 Justification du choix 

Nous avons choisi Node.js en raison de sa simplicité de programmation avec JavaScript. Node.js nous permet également de coder en temps réel avec le côté client et serveur écrits en JavaScript. L'outil est considéré comme très performant, même si pour un site de commerce électronique avec un faible nombre de visiteurs, cela n'est pas le plus important.

Nous avons aussi choisi d'utiliser le framework Express.js pour ses nombreux outils qu'il offre pour les applications web, ce qui va nous permettre de programmer de manière rapide. Il est également reconnu pour le développement d'API. Il va aussi nous permettre de programmer en groupe plus facilement avec la collaboration en réseau en temps réel.

# 2. Backend : base de données

SQLite 

## 2.1 Justification du choix 


################ (nous avons changer de technologie)

On a décidé d'utiliser SQLite pour sa légèreté et sa rapidité qu'il peut promouvoir. Il prend en charge la plupart des fonctionnalités de SQL standard que nous maîtrisons déjà. Nous n'avons également pas besoin de configuration spécifique pour le serveur, vu qu'il stocke toutes ses informations sur un seul fichier. Nous pouvons également retrouver une librairie SQLite3 sur Node.js qui nous permet d'utiliser SQLite. Nous avons décidé de ne pas prendre MySQL car nous n'aurons pas spécialement besoin de faire de grands schémas SQL, ce qui est le grand avantage de MySQL, mais le rend aussi plus compliqué à implémenter.

Avantages de SQLite :
- Faibles performances du serveur et besoins en mémoire (pratique car on ne connais pas encore les machines auquels on aura acces)
- Diminue la consommation d’énergie (moins de couts)
- Autonome et portable (tres pratique pour le cas de projet étudiant)
- pas besoin d'un serveur uniquement pour cela (contrairement a mySQL)

Inconvénients de SQLite :
- Ne peut gérer qu’une seule connexion à la fois (on ne sera jamais connecter à plusieurs sur la DB de toute façon)
- Les performances se dégradent lorsque la taille de la base de données augmente (notre DB ne sera pas gigantesque et ne devrait pas l'etre dans les années à venir)

################

Finalement, après discussion avec Mr noel à propos de notre utilisation de SQLite, celui ci nous a déconseiller de l'utiliser du à sa complexité de mise en production sans effaces les anciennes données. C'est pourquoi, nous allons donc finalement passer à MySql pour faire notre base de données. Celui ci est très pratique avec sa base de donnée relationnelle très efficace même si on à une légèrement perte en performance (qui ne sont pas importante pour un site web d'une petite entreprise). MySql va aussi apporter un système d'authentification ce que notre projet à besoin.


# 3. Frontend

React avec JSX

## 3.1 Justification du choix 

Nous avons décidé de choisir React en frontend pour ses performances avec la DOM virtuelle. React est également très connu, ce qui le rend intéressant à connaître pour la suite de nos travaux à l'Ephec. En plus de React, nous aurons le Framework JSX qui va nous faciliter la vie sur plusieurs points : il nous permet d'écrire directement du HTML dans les fichiers JavaScript, il permet un développement rapide et efficace grâce à une syntaxe efficace.

# 4. sources 

- Ionos, L. É. (2023, 27 juin). SQLite : présentation de la célèbre bibliothèque de programmes. IONOS Digital Guide. https://www.ionos.fr/digitalguide/sites-internet/developpement-web/sqlite/ 
- Kinsta. (2022a, décembre 19). Qu’est-ce que React.js ? Un regard sur la bibliothèque JavaScript populaire. Kinsta®. https://kinsta.com/fr/base-de-connaissances/qu-est-react-js/ 
- Kinsta. (2022b, décembre 19). Qu’est-ce qu’Express.js ? Tout ce que vous devez savoir. Kinsta®. https://kinsta.com/fr/base-de-connaissances/qu-est-express-js/ 
- Mobiskill. (2023, 26 septembre). Pourquoi utiliser React pour le développement Web en 2022 ?  https://mobiskill.fr/blog/conseils-emploi-tech/pourquoi-utiliser-react-pour-le-developpement-web-en-2022/#:~:text=Les%20applications%20React.,%C3%A9galement%20%C3%AAtre%20utilis%C3%A9s%20avec%20JSX. 
- Ravoof, S. (2023, août 22). Comprendre la technologie des bases de données : SQLite vs MySQL.Kinsta®. https://kinsta.com/fr/blog/sqlite-vs-mysql/ 
- Thomas, T., & Thomas, T. (2021, 3 juillet). Avantages et inconvénients de Node.JS | Software Developer India. Software Developer India | Votre Développeur de Logiciels Travaille Dans Nos Locaux En Inde. https://www.software-developer-india.com/fr/avantages-et-inconvenients-de-node-js/
