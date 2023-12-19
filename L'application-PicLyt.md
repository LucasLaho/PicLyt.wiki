# Présentation

_**PicLyt**_ est une application d'album photo partagé innovante conçue pour les amateurs de photographie qui souhaitent capturer, partager et revivre des moments spéciaux avec leurs proches. L'application offre une plateforme conviviale où les utilisateurs peuvent créer des albums photo collaboratifs, inviter leurs amis et/ou des membres de leur famille à y contribuer. 

Son but est de créer des souvenirs partagés à travers des photos et des commentaires. Avec PicLyt, chaque utilisateur peut créer des albums pour des événements spéciaux tels que le mariage de sa tante Caro, des voyages avec ses amis, la fête d'anniversaire de son chien, et bien plus encore.

## Fonctionnalités

Les fonctionnalités de l'application sont les suivantes : 
- **Création d'albums collaboratifs** : Les utilisateurs peuvent créer des albums photo et inviter d'autres personnes et le créateur a les pleins pouvoirs sur celui-ci
- **Partage facile** : Partagez des albums avec vos amis et des membres de votre famille via des liens partageables ou des invitations directes
- **Interactif** : Les membres de l'album peuvent laisser des commentaires et aimer les photos
- **Exploration (v2)** : Explorez des albums photo publics créés par d'autres utilisateurs, découvrez de nouvelles expériences autour de vous (ou pas) ...

## Plan marketing

### Utilisateurs

Les trois proto-personas suivant ont pour but de représenter des individus susceptibles d'utiliser notre application. Leurs différents objectifs, frustrations et personnalités sont des moyens de soutenir notre prise de décision quant à la conception de l'application.

![](https://github.com/LucasLaho/PicLyt/blob/main/images/image1.png)
![](https://github.com/LucasLaho/PicLyt/blob/main/images/image2.png)
![](https://github.com/LucasLaho/PicLyt/blob/main/images/image3.png)

### Applications compétitrices

- Google Photos :

(+) : Stockage gratuit de photos de haute qualité, reconnaissance faciale avancée, fonctionnalités de recherche puissantes  
(-) : Certains services premium sont payants, une expérience collaborative limitée

- FamilyAlbum :

(+) : Partage facile avec des membres de la famille, création automatique d'albums par mois, possibilité de tirage des photos  
(-) : Centré pour la famille, on ne peut pas créer d'album sur un thème particulier

- Cluster :

(+) : Albums privés et sécurisés, fonctionnalités de commentaires et de réactions, partage facile avec des groupes restreints  
(-) : Interface utilisateur parfois complexe, certaines fonctionnalités nécessitent un abonnement payant

### Valeur ajoutée

- Facilité d'utilisation : Une interface intuitive permettant même aux utilisateurs novices de créer et de partager des albums en toute simplicité
- Utilisation entièrement gratuite et sans abonnement premium 
- Confidentialité et contrôle : Les utilisateurs ont un contrôle total sur la confidentialité de leurs albums, avec des options pour les rendre publics, privés ou accessibles uniquement via des invitations directes
- Expérience collaborative : Les fonctionnalités de commentaires et d'interactions en temps réel favorisent l'engagement des utilisateurs, créant ainsi une expérience sociale et collaborative

## Plan technique

### User flow

Ce user flow représente l'ensemble des chemins possibles qu'un utilisateur peut prendre sur l'application. Celui-ci est temporaire et subira probablement des rajouts et/ou modifications. 

![](https://github.com/LucasLaho/PicLyt/blob/main/images/User%20Flow%20Template.jpg)

### Croquis

Ces croquis représentent différentes façons auxquelles nous avons pensé pour créer un album et ajouter des photos dans un album dans notre application.

![](https://github.com/LucasLaho/PicLyt/blob/main/images/Note_14_oct._2023_page-0001.jpg)
![](https://github.com/LucasLaho/PicLyt/blob/main/images/Note_14_oct._2023_page-0002.jpg)

### Wireframe

Le lien suivant redirige vers le wireframe de notre application. Il s'agit d'un schéma cliquable de la structure et des fonctionnalités de notre application.

https://www.figma.com/file/tqSt91FcscIvI01AKAOPhz/Untitled-(Copy)?type=design&node-id=0%3A1&mode=design&t=vuaTYIqaALsQ7DRd-1

En résumé, PicLyt offre une solution conviviale et collaborative pour les amateurs de photographie et les personnes souhaitant partager des moments spéciaux avec leurs proches, répondant ainsi à un besoin fondamental de connexion à travers les souvenirs visuels partagés, tout cela gratuitement.

# Journal de conception

## Prototype alpha

Nous avons effectué un premier rendu au cours de la conception de notre application.

### Evolution du concept de l'application

Au cours de multiples brainstorming, nous avons choisi d'apporter certains changements majeurs dans notre vision de l'utilisation de notre application. Certains peuvent être qualifiés d'accessoires mais apportent tout de même un confort d'utilisation non négligeable. Parmi les changements opérés, on retrouve : 

* _**La création de compte et l'inscription via les services annexes comme Google**_ : 

Ce changement intervient notamment car nous avons jugé important la création de compte obligatoire pour profiter au maximum des fonctionnalités de l'application comme notamment "Mettre des commentaires et rejoindre des albums". En effet, au premier abord, cela était facultatif au même titre que *visionner des vidéos Youtube sans compte est possible mais ne permet pas l'ajout de commentaire ou de Like par exemple*. 

Laisser cette liberté à l'utilisateur de créer ou non un compte englobe énormément de soucis au niveau même de ce que l'on veut apporter avec notre application car cela reviendrait à être un simple album comme les logiciels tiers déjà présent sur l'appareil de tout un chacun.

L'inscription via les services annexes comme Google a été choisi pour faciliter la création de compte étant présent sur pratiquement toutes les applications et sites Web de nos jours.

> Par exemple pour notre persona *Titouan* qui utilise fréquemment des applications mobiles, il se peut que sur chacune d'elles, il passe par l'alternative de création de compte à partir de Google qui facilite grandement les inscriptions sur de nouveaux sites, ainsi retrouver cette fonctionnalité lui sera nécessaire.

> Pour notre persona *Véronique* qui veut garder le contact avec ses proches, un album sans sociabilité ne lui sera pas nécessaire alors elle a besoin de pouvoir interagir avec ses proches sur une application dédiée pour le partage de souvenirs et les réseaux sociaux étant trop compliqués d'utilisation car permettant de faire bien plus comme créer des réels, etc.. notre application se retrouve facile d'utilisation et aussi convivial qu'un bon album physique.

* _**La réorganisation du menu principal**_ : 

Au tout début, lors de la connexion à l'application, nous avions choisi d'opter pour ce type de design : 

![](https://github.com/LucasLaho/PicLyt/blob/main/images/OldHomePage.png)

Mais nous avons jugé plus approprié de revoir cette disposition en y apportant du confort d'utilisation comme descendre le bouton "ajouter" vers la barre de navigation et inclure un bouton "Home" pour faciliter le retour entre plusieurs grosses navigations. Ceci pour toujours rendre plus fluide l'expérience utilisateur. 

> Tous nos personas pourront en bénéficier dont notamment *Véronique* car cela facilitera l'utilisation de l'application à une main en restreignant au maximum le besoin du persona à vouloir accéder à un bouton ou effectuer une action. L'ajout du bouton paramètre est là aussi pour aller toujours plus en profondeur dans cette optique en pouvant servir de changement de thème (Dark mode) et bien d'autres...

* _**L'ajout d'une boutique**_ : Ce changement intervient dans un soucis de financement de l'application. En effet, à l'exception des pubs, nous n'avons pas de réels sources de revenus. Dans un besoin de les rendre le moins envahissant possible pour ne pas nuire à l'utilisation de notre application car pouvant inciter les utilisateurs à se tourner vers leur application native d'album, nous avons opté pour l'ajout d'une boutique.

> Pour certains de nos utilisateurs potentiels qui souhaiteraient personnaliser au maximum leurs albums, cette boutique est là pour eux. Cela peut passer par: 

> ** L'ajout de photos et vidéos lourds et plus d'espace de stockage

> ** L'abonnement mensuel pour retirer les pubs

> ** L'ajout de création de plus d'albums photos, etc...

> ** L'ajout de la customisation d'albums photos via des fonds personnalisables par exemple

La liste des possibilités de la boutique est encore en pleine révision.

### Fonctionnalités

Parmi les fonctionnalités en date déjà présentes, on peut retrouver : 

** _**L'implémentation de la fonctionnalité de connexion et inscription**_ : Pour effectuer cela, nous nous sommes concentrés sur la mise en place de *Firebase* sur notre projet depuis lequel nous administrons la création de compte et la gestion des utilisateurs.

![](https://github.com/LucasLaho/PicLyt/blob/main/images/firebaseAuth.png)

** _**L'implémentation de la navigation entre nos différentes interfaces**_ : Pour effectuer cela, nous avons utilisé les fonctions de l'outil navController et Firebase en ce qui s'agit de conserver les informations de connexion (Session). Il y a toujours un problème présent qui nous permet de revenir sur l'écran d'accueil une fois déconnecté, mais seulement dans certaines conditions que nous n'avons pas encore décelées.

** _**L'implémentation de l'édition de la page profil**_ : (En cours de débogage) Les bugs présents sont notamment dûs au "rememberNavController" que l'on arrive pas à utiliser ainsi que le popUpTo qui ne fonctionne pas.

## Final

### Evolution de l'application

L'application a subi d'innombrables évolutions du prototype à l'alpha puis à la Bêta actuelle. On a commencé par opter par une BDD PostgreSQL puis nous nous sommes dirigés vers Firebase après avoir suivi les conseils du professeur en cours. 

Nous avons décidé d'ajouter une interface de "Boutique" pour pouvoir financer notre projet car jugeant les publicités très envahissantes. Le fonctionnement de la boutique est la suivante : 

- Plus d'espace de stockage pour les médias
- Pas de pubs (Les pubs de base seront très peu présentes)
- Personnaliser son fond d'écran et son profil (Comme Discord par exemple)

Ensuite nous nous sommes plongés sur une architecture au départ simpliste comme Google Photos puis avons décidé de nous démarquer en associant l'esthétique de Apple Photos avec celles des applications modernes (Barre de navigation, etc...) et aussi de nos goûts personnels.

### Fonctionnalités

Les fonctionnalités présentes sur l'application sont les suivantes : 
- **Création d'albums** : Les utilisateurs peuvent créer des albums et y ajouter des médias (Photos et vidéos)
- **Partage d'albums** : Les utilisateurs peuvent partager leurs albums avec des amis et ils pourront uniquement le consulter sans le modifier
- **Système d'amis** : Inviter des utilisateurs au moyen de leur pseudonyme pour les ajouter en tant que ami. Ils recevront une notification de leur côté

### Tests d'utilisabilité

Lors des derniers tests d'utilisabilité, la navigation et le système d'authentification avaient été testés via deux SEQ et un SUS visibles dans l'image ci-dessous. Les résultats des SEQ montraient que les tâches associées étaient considérées comme très faciles à réaliser avec une moyenne d'environ 6/7 pour les deux. Cela était aussi visible au niveau du SUS puisque les résultats étaient positifs et ne mettaient pas en avant de problème majeur.

![](https://github.com/LucasLaho/PicLyt/blob/main/images/testsprog.JPG)

Cependant, plusieurs commentaires nous avaient été faits et voici comment nous les avons réglés :
- Au niveau de la barre de navigation, l'ordre des icônes n'était pas considéré comme étant pratique ou usuel. Pour régler le soucis, nous avons placé l'icône "Profil" tout à droite et l'icône "Accueil" tout à gauche.
- Les écrans de connexion et d'inscription étaient trop semblables et le passage de l'un à l'autre n'était pas toujours notifié immédiatement par les testeurs. Pour régler le soucis, nous avons ajouté un titre "Connexion" et "Inscription" au dessus des TextField. Plus tard, nous avons ajouté le bouton de connexion via Google qui est venu de nouveau différencier les deux écrans. 
- Les TextField s'agrandissaient verticalement lorsqu'on appuyait sur la touche "Entrée" du clavier. Pour résoudre ce soucis, nous avons ajouté l'attribut "singleLine=true" dans les objets TextField.
- L'application ne connectait pas automatiquement l'utilisateur après son inscription. C'était actuellement un choix de notre part puisque c'est le cas de certains sites et applications. Après la remarque des testeurs, nous nous sommes dit que si cela semblait logique pour eux, il était plus logique de mettre en place cela. Nous sommes donc revenus en arrière.
- Lorsqu'un utilisateur se connectait ou s'inscrivait, une erreur s'affichait lorsque son mot de passe faisait moins de 6 caractères mais cela n'était pas indiqué dans le message d'erreur. Nous avons donc ajouté des tests sur la chaîne de caractères et désormais, dans le cas où le mot de passe est moins long que 6 caractères, le message d'erreur l'indique bien.