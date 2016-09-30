# Cahier des charges 

## Introduction

Cette application web est développée en relation avec le projet de développement mobile. La partie développement mobile nous servira de client. Elle nous permettra d'enregistrer des informations lors d'une activité physique (vitesse, temps de parcours, nombres de pas, position gps, etc...). La partie web nous permettra d'afficher ces informations d'une façon plus détaillé que pour l'application, on pourra aussi y comparer nos statistiques avec nos amis et donc les motiver de terminer les défis physiques proposées avant nous. 

Plus précisément, l'application web permettra de visualiser les données sous forme de graphes et d'histogrammes. Il sera non seulement possible de comparer les données entre utilisateurs mais aussi de comparer les données de différents jours selon une plage définie. Les utilisateurs pourront s'identifier sur la page web grâce au compte qu'ils auront créé préalablement sur le smartphone. 



## Objectifs 

**Principales**

* Stockage des informations concernant l'utilisateurs qui sont mesurées et envoyées par le mobile sur une base de donnée.
1. ID/ Mot de passe de l'utilisateur (L'utilisateur devra posséder un compte pour se connecter ou devra en créer un)
2. Informations personnelles de l'utilisateurs (nom, prénom, âge, adresse email, poids, taille )
3. Données mesurées d'un effort physique (distance parcouru, nombre de pas effectués, durée, calories brûlées, la date, la vitesse et **optionnel** les tracés GPS )

* Présentation graphique des informations simple et agréable à utiliser.
1. Les informations de l'utilisateurs sont présentées sous forme de formulaire
2. Les données mesurées et stockées sont présentées sous forme de graphique(pour un effort physique précis), d'histogramme (dès qu'on compare plus de deux effort physique, tous traitant la même données sur une période t choisie) ou sous forme de données écrites (en cas de comparaison de deux efforts physique)


* Possibilité de comparer des échantillons de données
1. L'utilisateur peut comparer deux à plusieurs échantillons (données d'un effort physique) personnels 
2. **Optionnel** l'utilisateur peut comparer ces efforts physiques avec ceux d'un autre utilisateurs 

* Possibilité de paramétrer ces comparaisons 
1. Choix du nombre d'échantillons à comparer
2. Choix des échantillons à comparer
3. Choix d'une plage de données


* **Optionnel** La possibilité d'ajouter, supprimer des amis et partager nos statistiques avec ceux-ci
1. L'utilisateur peut rechercher un ami
2. L'utilisateur peut ajouter un ami/ supprimer un ami
3. L'utilisateur peut accéder à certaines données de son amis (les efforts physiques, **Optionnel ** ces réussites, médailles)


* **Optionnel** Etablissement d'un classement général, c'est à dire que tous les utilisateurs ont accès à un classement (meilleurs distance/temps)
* **Optionnel** Possibilité de motiver nos amis par FitPoke (message de motivation)



