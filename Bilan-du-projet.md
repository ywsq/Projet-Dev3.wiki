# 0. Lien de la vidéo de présentation du projet 
_[La vidéo doit être déposée dans votre canal d'équipe Teams]_

# 1. Bilan de la web app réalisée

_[Êtes-vous arrivés à un objectif satisfaisant dans le cadre de ce projet ? Chacune des phases a-t-elle été correctement menée à bien?  Le client est-il content?  Et vous ? Que faudrait-il ajouter ? ]_

_[Y a-t-il des bugs résiduelles ou une dette technique ? Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées. A refaire, comment améliorer l'application ?]_

Bilan de la web app réalisée

Nous sommes arrivés à un résultat satisfaisant en nous basant sur ce qui a été vu en cours théorique car nous avons exploré tous les points de matière abordés dans ce cours. Nous avons essayé de réaliser chaque partie du projet parfaitement pour qu'il ne subsiste aucun bug majeur. Malheureusement, nous n'avons pas eu le temps nécessaire pour complètement finir ce projet, mais nous avons mis tous nos efforts dans les points les plus importants qui en font une application fonctionnelle.

- Objectifs et Phases du Projet :

Objectifs Atteints : Nous avons atteint un niveau de satisfaction élevé en intégrant les fonctionnalités clés telles que la gestion des produits, le panier d'achat, la gestion des clients et le système d'administrateurs. Ces fonctionnalités ont été testées et validées, montrant un bon fonctionnement global.

Phases Réalisées : Toutes les phases majeures, de la conception à la mise en œuvre, ont été menées à bien. La planification, le développement front-end et back-end ont été réalisés avec rigueur et attention aux détails.

- Satisfaction du Client et de l'Équipe :

Client Satisfait : Le client est satisfait de ce que nous avons accompli. Même s'il savait que le projet ne serait pas entièrement terminé, il a pu obtenir un prototype fonctionnel qui répond à ses attentes et sur lequel il peut se baser pour de futures améliorations.

Satisfaction de l'Équipe : Nous sommes également satisfaits de notre travail, car nous avons pu mettre en pratique les concepts théoriques appris en cours. Toutefois, nous sommes conscients qu'il reste des aspects à améliorer et des fonctionnalités à compléter.

- Améliorations Futures :

Fonctionnalités à Ajouter : Pour atteindre la version finale idéale, il faudrait ajouter des fonctionnalités comme des recommandations de produits, une gestion plus avancée des utilisateurs et un moyen de payement.

- Éléments Défectueux :

Plan pour les Futures Versions : Pour les versions ultérieures, il serait judicieux d'intégrer des tests automatisés plus exhaustifs et de renforcer la sécurité, notamment en matière de protection des données personnelles et de prévention des attaques courantes (XSS, CSRF).

_[Y a-t-il eu des changements d'architecture durant le projet, pour quelles raisons ?]_

# 2. Points forts du projet

_[Eléments que vous souhaitez mettre en avant pour l'évaluation : réalisation particulièrement qualitative, dépassements, bonus originaux, ... ]_

## Global 

Le projet a été mené à bien grâce à une répartition efficace des tâches et une collaboration étroite entre les membres de l'équipe. Chacun a apporté des contributions significatives, ce qui a permis de réaliser un site web fonctionnel, sécurisé, et agréable à utiliser. Voici un résumé des points forts du projet, basé sur les contributions individuelles de chacun :
L'équipe a su conjuguer ses efforts pour offrir une solution complète et bien intégrée, tant sur le plan du frontend que du backend. L'interface utilisateur (UI) et l'expérience utilisateur (UX) ont été particulièrement soignées, en répondant aux attentes spécifiques du client et en s'assurant que le site soit à la fois professionnel et convivial.

## Alex

Pour ma part, je me suis occupé du panier et des commandes. Malgré le fait que j'ai eu du mal à faire certains points, j'ai pu réaliser ce que je voulait afin d'avoir un résultat satisfaisant et fonctionnel dans l'ensemble. Cela comprend le fait de pouvoir ajouter et enlever des articles du panier facilement en accord avec la base de données. De plus, j'ai également codé une fonction permettant d'enregistrer les commandes des clients dans la base de données ainsi qu'une fonction permettant de voir les commandes des clients tout en voyant leur status pour les admins. Il y a le status "in review", qui indique que la commande a été prise en compte et sera bientôt traitée. Le status "cancel", indique que la commande a été annulée mais est toujours enregistrée dans la base de donnée. Pour finir, le status "delivered" indique que la commande a bien été livrée même si nous n'utilisons pas cette fonctions mais elle sera utile pour le client. Je me suis également occupé de faire des tests unitaires pour que le site soit toujours fonctionnel.
En conclusion, j'ai pu travailler majoritairement sur le côté frontend du site et j'ai également pu faire du backend en modifiant la base de données ou en créant des requête API pour permettre les ajouts que j'ai fait.

## Gaetan

Personnellement, dans ce projet, je me suis principalement occupé de mettre en place le backend (API, JWT, DB), de la mise en ligne du site sur nos VPS, et de la sécurité du site. J'ai également fait du frontend, mais beaucoup moins que les autres membres de mon groupe qui préféraient travailler sur ces parties-là. À la fin de ce projet, je pense avoir vraiment réussi à apprendre et comprendre comment mettre un site en ligne avec une base de données, un frontend et un backend.

Parmi les ajouts originaux que j'ai pu implémenter, par rapport aux autres groupes, on peut citer l'utilisation de deux tokens pour la connexion d'un utilisateur (un token de connexion et un token de rafraîchissement). Nous avons aussi tenté d'optimiser le site, notamment en travaillant sur l'optimisation d'une image et en cherchant des ressources pour savoir quoi améliorer à l'avenir. J'ai également pu faire des tests de fréquentation du site avec Locust. Et dernièrement un dernier points original qui me viennent à l'esprit, est la sauvegarde automatique de la base de données dans le cloud (mon Google Drive) que j'ai implémentée.

## Yassa
J'ai implémenté les pages admins et les pages des visiteurs. De manière globale j'ai majoritairement contribué à la direction UI et UX de la web app. Plusieurs aspects de l'expérience utilisateur a été pensé en amont, également, j'ai créé une maquette et prototype sur figma afin de gagner du temps lors de la conception des pages. Cela permet de définir un style homogène que tous les membres de l'équipe devront respecter lors de la conception des pages. La demande du client était clair sur ce point, il voulait un site qui soit agréable de par son utilisation et son visuel pour les utilisateurs. L'homogénéité, la cohérence, la pertinence, et une bonne disposition rendent la navigation fluide. L'UI à été refaite sur demande du client, parce que l'UI rendait cheap et il voulait donner un sentiment d'un site professionnel aux visiteurs.
L'UX à été refaite suite à un test et des remarques que nous avons effectué sur une personne tierce au projet, d'après cette personne, il avait du mal à trouver un moyen de créer un compte utilisateur, alors j'ai rajouté des call to action incitant à s'inscrire dans les pages visiteurs.
Les pages sont quant à elles responsive sur les appareils à écran horizontal (pc, tablettes en portrait) mais n'est pas adapté aux écrans verticaux (téléphone) car cela est chronophage d'optimiser chaque pages pour le rendre responsive à chaque format. J'ai priorisé le responsive sur les pc puisque ce sera le principal appareil sur lequel le site sera utilisé.
Les pages admin ont pu être implémentées avec l'option d'ajout et gestion d'articles, de clients, d'administrateurs.
A partir de l'interface admin, les articles peuvent être créé, modifié et également la page des produits possède une pagination et un tri ascendant ou descendant selon l'ID, le nom, le stock ou le prix. La pagination et le tri est fait en reprenant tous les articles de la db et en appliquant une logique basé sur l'ensemble des données prises de la db. L'inconvénient de cette approche est que cela peut entraîner des baisses de performance au fur et a mesure que le nombre de produits augmente car un plus grand nombre de donnees devront être chargées de la db. La solution serait de gérer cela en faisant des requetes au fur et à mesure que l'on scrolle ou que l'on passe à une autre page. Cela augmente le nombre de requête mais cela est mieux a implémenter niveau performances. 


# 3. Bilan de la Collaboration

[Quelles conclusions tirez-vous de cette collaboration au niveau des interactions, des outils, du temps?  Que changeriez vous une prochaine fois pour améliorer ça? Proposez des pistes/mesures **concrètes**. ]

## Bilan de l'organisation du groupe

Nous avons tous pu nous organiser et passer à peu près le même temps sur le projet afin que tous le monde puisse contribuer de manière équitable. Nous travaillions le weekend surtout et mettions à jour nos avancées chaque mardi, lors de la réunions de groupe.

- Planification et Conception :

Analyse des besoins : Nous avons commencé par une analyse des besoins pour déterminer les fonctionnalités essentielles du site. Chacun a apporté des idées sur les caractéristiques indispensables, comme la gestion des produits, le panier d'achat, et le système de paiement.

Maquettes : Une fois les besoins identifiés, nous avons créé une maquettes. Un membre du groupe s'est concentré sur cette tâche, en utilisant des outils comme Figma, afin de visualiser l'interface utilisateur.

- Développement Front-End :

REACT/CSS : Un membre s'est spécialisé dans la structure REACT et un autre sur la mise en forme CSS du site, garantissant une interface utilisateur attrayante et intuitive.

- Développement Back-End :

Base de données : Tous les membres ont travaillé sur la conception et la gestion de la base de données, en utilisant MySQL. Ils ont mis en place les tables nécessaires pour gérer les utilisateurs, les produits, les commandes, etc.

Serveur et API : Un autre membre a développé l'API et les services back-end, en utilisant Node.js et Express. Cela incluait la gestion des sessions utilisateur, l'authentification, et l'intégration des systèmes de paiement.

- Tests et Qualité :

Tests unitaires et intégration : Nous avons tous participé à l'écriture et à l'exécution des tests unitaires et d'intégration pour s'assurer que chaque composant du site fonctionne correctement et que l'ensemble est bien intégré.

Test utilisateur : Nous avons aussi effectué des tests utilisateurs en invitant des amis et des collègues à naviguer sur le site et à nous fournir des retours, que nous avons utilisés pour effectuer des ajustements et des améliorations.

## Bilan de l'utilisation de Git

Les outils Git nous ont aidé à nous organiser et à avancer plus facilement dans le projet.

- Gestion de version et collaboration :

Branches et Fusion : Chaque membre du groupe a travaillé sur des branches individuelles pour développer des fonctionnalités spécifiques. Cela a permis de paralléliser le travail sans risquer de conflits majeurs dans le code. Les branches étaient fusionnées dans la branche principale après validation, ce qui garantissait une intégration continue et stable.

Commits fréquents et significatifs : Nous avons pris l'habitude de faire des commits fréquents avec des messages clairs et descriptifs. Cela a facilité le suivi des modifications et la compréhension de l'évolution du projet par tous les membres.

- Documentation et Communication :

Wiki : Le wiki de notre dépôt GitHub a été utilisé pour documenter les décisions importantes, les conventions de codage, et les guides d'utilisation des outils et technologies. 

## Bilan de l'utilisation du gestionnaire de tâches

Le gestionnaire de tâches a permis un avancement plus fluide dans notre travail parce que chacun savait ce qu'il avait à faire pour la semaine et pouvait avancer à son rythme.

- Organisation et Planification :

Définition des Tâches : Nous avons utilisé un gestionnaire de tâches, tel que Github Project, pour définir clairement chaque tâche à accomplir. Les tâches étaient décrites en détail, avec des objectifs spécifiques et des critères d'achèvement clairs, ce qui a permis de minimiser les ambiguïtés et d'assurer une compréhension commune.

Priorisation : Les tâches étaient priorisées en fonction de leur importance et de leur urgence. Cela nous a aidés à nous concentrer sur les aspects critiques du projet et à respecter les délais. Chaque membre savait quelles tâches étaient les plus urgentes et pouvait ajuster son travail en conséquence.

- Suivi de l'Avancement :

Tableaux Kanban : Nous avons utilisé des tableaux Kanban pour visualiser l'état d'avancement des tâches. Les colonnes du backlog nous ont permis de suivre facilement le progrès de chaque tâche et de détecter rapidement les blocages.

Mises à Jour Hebdomadaires : Lors de nos réunions de groupe chaque mardi, nous mettions à jour le gestionnaire de tâches pour refléter les progrès réalisés. Chacun expliquait l'avancement de ses tâches et signalait les éventuels problèmes rencontrés, ce qui facilitait la répartition des efforts et la résolution des difficultés.

- Collaboration et Communication :

Assignation des Tâches : Chaque tâche était assignée à un membre spécifique du groupe, ce qui clarifiait les responsabilités et évitait les chevauchements. Cela a également permis à chacun de se concentrer sur ses propres objectifs tout en contribuant à l'avancement global du projet.

Adaptabilité et Flexibilité :

Réévaluation Continue : Nous avons régulièrement réévalué les tâches en fonction des nouvelles informations et des défis imprévus. Cette flexibilité nous a permis d'adapter notre planification en temps réel et de répondre rapidement aux changements de priorités ou aux obstacles techniques.

Suivi des Dépendances : Le gestionnaire de tâches nous a aidés à suivre les dépendances entre les tâches. Cela a assuré que les prérequis étaient complétés avant de commencer des tâches dépendantes, réduisant ainsi les risques de retard.

## Temps consacré au projet 

Nous avons tous consacré beaucoup de temps et d'énergie à ce projet afin de le faire le plus complet possible et pour que chaque membre du groupe soit satisfait du résultat.

[Tableau à adapter à votre projet sur base de vos timesheets] => voir Excel dans le teams

_[+ analyse réflexive : Qu'avez-vous pensé de l'investissement en temps ? Comment les efforts ont-ils été réparti dans le projet ? Le travail a-t-il été équilibré entre vous?  ]_
cccBilans individuels

_[Ne pas oublier de remettre le formulaire individuel qui fera office de rapport individuel.]_

**Alex**

Je suis très satisfait du travail accomplis lors de ce projet, non seulement par rapport au travail fourni mais aussi pour notre travaille d'équipe qui  nous a permis d'apprendre à développer en équipe et avec des outils comme github. Je serait désormais capable de recréer un projet comme celui-ci seul, même si ça prendrait plus de temps, grâce à toute la matière assimilée au long de la création de notre Web app.

J'ai apprécié travailler sur ce projet. En effet, il m'a permis d'apprendre beaucoup de matière et de comprendre mieux les points de matière vus en cours théorique. De plus, ça m'a permis d'améliorer mes compétence en gestion de temps et travail de groupe pour que je puisse travailler avec plus d'efficacité sur mes futur projets. Ce projet sera donc une étape importante de mon parcours scolaire.

**Yassa**

Je suis satisfait du travail accompli pas seulement pour l'aspect final de la Web app et son fonctionnement mais également pour le travail en équipe effectué. Le travail en équipe s'est deroule de manière fluide de manière générale. Malgré que l'on soit un groupe de 3, on a su repartir les charges entre nous et avancer chacun de manière cohérente et en gardant contact des avancées.
J'ai pu mettre en pratique des notions que j'ai vu au cours et cela m'a permis de découvrir le react. Au debut, il a fallu s'adapter très vite au langage afin de commencer le plus tôt de travailler avec. Cela a été un défi mais m'a permis d'être familié avec un langage très populaire et de plus en plus répandu dans le monde professionnel. De plus les autres membres du groupe m'ont beaucoup apporte également par le partage de leur connaissances et compréhension de leur tâches. Régulièrement nous échangeons et expliquons ce que nous avions appris et implémenté pour que les autres membres puissent faire de même et participer aux différents aspects de la conception, que ce soit backend ou frontend.

**Gaetan** 

À la fin de ce projet, je suis très content du résultat final que nous avons obtenu. Avec ce projet terminé, j'estime avoir appris énormément de choses sur le fonctionnement d'un site en ligne avec une base de données, un frontend et un backend. Je serais désormais capable d'en recréer un de mon côté, par exemple pour un projet personnel, de A à Z.

La chose la plus importante dans ce type de projet je trouve, n'est pas nécessairement de tout faire parfaitement à 100% (comme une couverture de tests à 100% ou l'absence totale de failles (ce qui demande un temps de travail trop conséquent et est complique du à notre apprentissage de nouvelles choses chaque semaine). Mais je trouve que l'objectif de ce type de projet est plutôt de toucher à tout et d'avoir une idée de toutes les choses que l'on devrait mettre en place lors de vrais projets concrets et de savoir à quoi l'on devrait faire attention.

Enfin, ce projet nous a souvent permis de prendre du recul sur ce que nous faisions grâce aux réunions que nous avons eues avec notre tuteur. Ces réunions nous ont donné une vision plus large et critique du projet, que nous tentons d'adopter de plus en plus pour les futur projets.
