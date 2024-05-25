# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

Node.js avec Express.js

## 1.1 Justification du choix 

Nous avons choisi Node.js en raison de sa facilité d'utilisation et de sa compatibilité avec JavaScript, qui est un langage que nous connaissons bien. Node.js offre une plateforme d'exécution coté serveur pour javascript, ce qui permet une programmation en temps réel et une communication entre le serveur et le client. De plus, Node.js est considéré comme très performant, même si pour un site de commerce en ligne avec un petit nombre de visiteurs, cela n'est pas le plus important.

Nous avons aussi choisi d'utiliser le framework Express.js pour ses nombreuses fonctionnalités qu'il offre pour les applications web. Express.js facilite la création d'application web robuste et flexible et est également reconnu pour le développement d'API. Il va aussi nous permettre de programmer en groupe plus facilement avec la collaboration en réseau en temps réel.

# 2. Backend : base de données

MySQL Workbench

## 2.1 Justification du choix 

Finalement, après discussion avec M. Noel à propos de notre utilisation de SQLite, il nous a déconseillé de l'utiliser dû à sa complexité de mise en production sans effacement des données existantes. C'est pourquoi, nous allons donc finalement passer à MySql pour faire notre base de données. Celui ci est très pratique avec sa base de donnée relationnelle très efficace même si on a une légère perte de performance (qui n'est pas importante pour un site web d'une petite entreprise). MySQL va aussi apporter un système d'authentification robuste, ce dont notre projet à besoin.

# 3. Frontend

React avec Tailwind CSS

## 3.1 Justification du choix 

Nous avons décidé de choisir React pour le développement frontend pour sa popularité et de sa grande communauté de développeurs. React est une bibliothèque javascript pour la construction d'interfaces utilisateurs qui est maintenue par Facebook. Elle permet aussi de créer des applications web performantes et interactives.
En plus, React permet d'utiliser des composants que l'on peut réutiliser, ce qui permet de faire évoluer le site plus facilement.
Nous avons aussi choisi d'utiliser Tailwind pour styliser les pages parce que tailwind est un framework CSS de bas niveau, qui permet d'avoir un grand contrôle sur le style des pages.
Tailwind CSS peut également être personnalisable, ce qui permet de créer des designs uniques. De plus, il est compatible avec React.

# 4. sources 

- Ionos, L. É. (2023, 27 juin). SQLite : présentation de la célèbre bibliothèque de programmes. IONOS Digital Guide. 

https://www.ionos.fr/digitalguide/sites-internet/developpement-web/sqlite/ 

- Kinsta. (2022a, décembre 19). Qu’est-ce que React.js ? Un regard sur la bibliothèque JavaScript populaire. Kinsta®.

https://kinsta.com/fr/base-de-connaissances/qu-est-react-js/

- Kinsta. (2022b, décembre 19). Qu’est-ce qu’Express.js ? Tout ce que vous devez savoir. Kinsta®. 

https://kinsta.com/fr/base-de-connaissances/qu-est-express-js/

- Mobiskill. (2023, 26 septembre). Pourquoi utiliser React pour le développement Web en 2022 ?  

https://mobiskill.fr/blog/conseils-emploi-tech/pourquoi-utiliser-react-pour-le-developpement-web-en-2022/#:~:text=Les%20applications%20React.,%C3%A9galement%20%C3%AAtre%20utilis%C3%A9s%20avec%20JSX. 

- Ravoof, S. (2023, août 22). Comprendre la technologie des bases de données : SQLite vs MySQL.Kinsta®. 

https://kinsta.com/fr/blog/sqlite-vs-mysql/

- Thomas, T., & Thomas, T. (2021, 3 juillet). Avantages et inconvénients de Node.JS | Software Developer India. Software Developer India | Votre Développeur de Logiciels Travaille Dans Nos Locaux En Inde. 

https://www.software-developer-india.com/fr/avantages-et-inconvenients-de-node-js/