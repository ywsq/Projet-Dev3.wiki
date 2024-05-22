# Optimisation d'une image

Comme vu au cours théorique, optimiser une image est important pour rendre un site fluide et éviter que le client parte à cause de la lenteur du site. C'est pourquoi nous allons le faire ici avec notre image de fond qui apparaît sur la première page du site. Actuellement, nous pouvons voir que l'image pèse 941 KB et que Chrome met 9 ms à la récupérer :
![image](https://github.com/ywsq/Projet-Dev3/assets/104975033/ce4a0004-f3ec-4857-85e5-615f9bbad4fc)

Tentons maintenant de faire mieux en compressant l'image sans diminuer sa qualité visuelle (en supprimant juste les informations inutiles qu'elle contient) : 
![image](https://github.com/ywsq/Projet-Dev3/assets/104975033/ea3c573e-3c9f-4078-957c-86ed2c71ab7b)

Ensuite, nous allons pouvoir réellement diminuer sa qualité :
![image](https://github.com/ywsq/Projet-Dev3/assets/104975033/54ae2bc8-e153-440f-8d04-2303dfeb3fea)
Avec l'objectif d'avoir tout de même une belle photo en page de garde, nous n'avons pas tenté de la rapetissir davantage pour garder sa qualité originale.

Une chose à ne pas oublier de faire est aussi de mettre les image au dimension utilisé sur le site (dans notre càs nous utilisions toute l'image)


# Utilisation de 2 tokens

Dans notre site, pour gérer la connexion des utilisateurs, nous allons utiliser deux tokens. Le premier token sera utilisé pour accéder aux ressources personnalisées. Celui-ci aura une courte durée (1h) dans un but sécuritaire, car cela minimise les risques en limitant la fenêtre d'opportunité pour les attaquants en cas de compromission. Le second token sera un token de rafraîchissement. Celui-ci aura une durée d'une semaine et servira à actualiser le premier token d'accès, prolongeant ainsi les sessions utilisateur sans nécessiter de re-authentification fréquente, ce qui améliore l'expérience utilisateur. Cette séparation permet également une gestion plus fine des permissions et une meilleure protection des données sensibles.


# Test de fréquentation du site avec lucost 

Lors des tests de charge réalisés avec un nombre croissant d'utilisateurs, de 0 à 100, les résultats révèlent une augmentation progressive du nombre de requêtes par seconde (RPS), atteignant 9,4 pour 100 utilisateurs, sans qu'aucun échec de requête notable ne soit observé. Le temps de réponse diminue initialement de manière significative, passant de 120 ms à 37 ms lorsque 100 utilisateurs sont simultanément en ligne, en raison probablement du remplissage du cache, ce qui permet une réponse plus rapide. Cependant, ces résultats indiquent une bonne gestion de la charge jusqu'à 100 utilisateurs, avec environ une dizaine de requêtes par seconde.

Voila le liens du fichier pour lancer lucost (ce petit code python va lancer un serveur web en local ou l'on peut lancer les tests) : [ici](https://github.com/ywsq/Projet-Dev3/blob/main/web/locust%20test/locustfile.py)

![image](https://github.com/ywsq/Projet-Dev3/assets/104975033/22379a0f-7aa7-43d4-b29f-875a060dba8b)

Nous avons aussi ensuite tester la charge du site avec beaucoup plus de requetés à la secondes et remarquer que celle ci pouvait rater lorsque nous arrivions aux 50 requêtes par secondes.


# Outils d'analyse performance du site par google

À la fin du projet, nous avons également décidé d'effectuer une analyse de notre site à l'aide des outils de Google, notamment "PageSpeed". Ce test nous a permis d'obtenir des indications de la part de Google sur les aspects à améliorer sur notre site. Malheureusement, faute de temps, nous n'avons pas pu mettre en pratique leurs nombreux conseils, mais l'analyse était tout de même intéressante (par exemple : images non optimisées, absence de descriptifs pour certaines images, etc.).

Un élément crucial que nous avons découvert était que notre page d'accueil se chargeait sur en moins de 3 secondes dans son ensemble : 220 ms, sachant qu'un bon site doit se charger en moins de 3 secondes. Cependant, nous avons également constaté que cette performance n'était observée que sur PC, tandis que sur téléphone, cela prenait 770 ms, une observation que nous n'avions pas remarquée auparavant du à nos développement sur pc. Voici le rapport complet en ligne généré par Google :
[Rapport](https://pagespeed.web.dev/analysis/https-dev3-l2-2-ephec-ti-be/nd94539u7q?form_factor=mobile)

# Test du site par un inconnu

Pendant les vacances de printemps, nous avons profité de l'avancement satisfaisant de notre projet pour faire tester le site par le client et par une personne extérieure à notre équipe. Le client s'est montré très satisfait de l'évolution du projet et a surtout mentionné l'implémentation des pages de commande et de leur aspect juridique, mais malheureusement, nous n'auront pas le temps de les réaliser. Faute de temps, notre client n'a pas pu nous donner beaucoup plus de retours, c'était là son seul commentaire.

Cependant, comme mentionné précédemment, nous avons également fait tester le site par une personne extérieure à notre projet. Cette personne nous a fait des remarques constructives et était impressionnée par le professionnalisme du design du site. Son principal commentaire concernait la difficulté à trouver la page de création de compte sur celui ci, car nous proposions uniquement la connexion dans la barre de navigation principale. Nous avons résolu ce problème en ajoutant plusieurs boutons sur le site incitant les clients à créer un compte, redirigeant directement vers la page de création de compte. Ensuite, il a également mentionné que la barre inférieure prenait trop de place, un aspect que nous devons encore modifier. Enfin, nous lui avons demandé si toutes nos icônes et la barre de navigation permettaient une navigation fluide sur le site sans avoir à chercher les boutons, et il a trouvé que tout était parfaitement intuitif.

# Sauvegarde de la DB

Comme déjà dit précédemment dans ce wiki, sauvegarder notre base de données à un seul endroit est très risqué (surtout si ce n'est pas notre matériel, par exemple un VPS). C'est pourquoi nous avons mis en place des sauvegardes automatiques tous les jours avec le site SimpleBackup. Ce service va se connecter au VPS, puis à la base de données (car celle-ci n'est pas directement accessible depuis l'extérieur pour des raisons de sécurité), pour faire une copie de la base de données et la transformer en un fichier compressé qu'il va sauvegarder dans le Google Drive de Gaetan (et plus tard dans celui de l'entreprise). Ainsi, en cas de problème, SimpleBackup pourra décompresser ce fichier et nous restituer la dernière sauvegarde de la base de données (avec un maximum d'un jour de retard).

![image](https://github.com/ywsq/Projet-Dev3/assets/104975033/0002eb36-23d9-4ea2-9c90-17fefb61e0f6)

# RESPONSIVE
Le site web que nous avons développé est conçu pour être responsive uniquement sur les écrans horizontaux (comme les ordinateurs et les tablettes en mode paysage). Cette décision a été prise en raison des contraintes de temps et des nombreuses tâches parallèles qui étaient prioritaires. La réactivité sur les écrans verticaux (comme les téléphones en mode portrait) n'a pas été implémentée. Intégrer cette fonctionnalité aurait nécessité un temps de développement supplémentaire significatif qui n'était pas disponible dans les délais impartis.