# Trails of Wonder

Trails of Wonder est une **application mobile** sur laquelle des utilisateurs peuvent **créer des chasses au trésor** de toutes pièces puis les **partager** à leurs amis ou à la communauté via un hub. L'application permet ensuite à ces derniers de **participer** aux chasses étape par étape, tout en étant guidés par l'application.

## Public cible

L'application s'adresse d'une part aux voyageurs et amateurs de randonnée, pouvant se servir de cet outil comme d'un guide de voyage, tout comme aux organisateurs d'activités en plein air (associations étudiantes, colonies, écoles), profitant de l'application pour les assister dans leur tâche.

Vous pouvez consulter les [proto-personas](https://github.com/SamuelFreydier/TrailsOfWonder/wiki/Proto%E2%80%90personas) pour avoir une meilleure représentation du public cible.

### Proto-personas

Cette section présente une poignée d'archétypes d'utilisateurs cibles de l'application.

#### Timothée Grand, 21 ans, étudiant membre du BDE de son école d’ingénieurs en informatique à Clermont-Ferrand

**Organise des événements pour les étudiants de l’école.**

**Passions** :
- La randonnée
- Les enquêtes
- Les jeux de société
- Pékin Express

**Personnalité** :
- Sociable
- Amical 
- Espiègle
- Fourbe
- Aventureux

**Objectifs** :

Il souhaiterait organiser des chasses au trésor ou courses d’orientation avec des récompenses à la clé, opposant différentes équipes composées des étudiants de l’école. La région regorge de paradis naturels à découvrir, ainsi que la merveilleuse ville de Clermont-Ferrand. Il voudrait ainsi organiser des chasses au trésor ludiques de façon récurrente, notamment pour aider les nouveaux étudiants à s’intégrer.

**Frustrations** :

Ayant déjà organisé ce genre d’activités, il lui est déjà arrivé que des indices se perdent entre le jour de la préparation et le jour de la chasse (intempéries, vent, animaux, vol), ce qui cassait complètement le jeu. De plus, il était donc forcé d’être présent en cas de mauvaise surprise de ce genre, ce qui n’était pas de tout repos, et pas toujours possible si plusieurs équipes s’affrontent et vivent l’aventure à divers endroits. Enfin, il n’est pas forcément évident de faire démarrer l’aventure à toutes les équipes au même moment (contraintes d’organisation et retards). La meilleure manière est donc d’utiliser un chronomètre pour pouvoir effectuer les chasses de manière asynchrone, ce qui est difficile à mettre en place pour une chasse créée manuellement.

**Comportements** :

Timothée utilise fréquemment les réseaux comme Discord ou WhatsApp, où les équipes peuvent communiquer avec lui durant toute la durée de l’événement (pour confirmer un indice, l’organisation de l’événement, ou pour toute situation anormale).
De plus, il dispose d’un Drive pour stocker des photos et des sons relatifs aux indices, puis les distribuer via les réseaux susmentionnés.

#### Karine Fanget, 42 ans, mère de 2 enfants de 10 et 7 ans, enseignante d’EPS au collège Jules Vallès du Puy-en-Velay.

**Accompagne les sorties en plein air de l'école et organise les courses d'orientation du programme d'EPS.**

**Passions** :
- Le sport
- Les randonnées

**Personnalité** :
- Sérieuse
- Autonome
- Organisée
- Efficace et impliquée dans son travail (parfois même bourreau du travail)

**Objectifs** :

Dans le cadre de son cours d’EPS, les élèves doivent réaliser des courses d’orientation et être évalués en conséquence selon leurs performances. Elle accompagne également les élèves lors de sorties en tous genres (classes vertes). Elle aimerait donc pouvoir surveiller efficacement les élèves, tout en ayant un retour fiable sur leurs compétences, leurs difficultés, leur score et leur progression...

**Frustrations** :

Les élèves, encore en jeune âge, ont tendance pour la plupart à se perdre et à vagabonder en forêt. Elle aimerait pouvoir les surveiller durant la course pour des questions de sécurité, mais aussi pour les aider en cas de panique. De plus, malgré l’aide d’autres enseignants, il y a bien trop de groupes à gérer, avançant chacun à leur propre rythme.

**Comportements** :

Karine automatise le plus possible tout ce qu’elle peut dans sa vie. Elle utilise des applications pour prédire ses repas de la semaine, ou ranger automatiquement ses tâches à faire dans une TODO List répartie sur une semaine.

#### Joseph Giraudier, 65 ans, retraité, mari de Marie Giraudier, 64 ans, retraitée également, père de 3 enfants et grand-père de 6 petits-enfants.

**Profite de sa retraite pour faire les voyages dont il a toujours rêvés avec sa femme, vers des contrées lointaines et inconnues.**

**Passions** :
- L'histoire (l'Histoire en général + les cultures locales)
- La faune et la flore, en particulier les arbres et les oiseaux
- Les randonnées
- Aller au restaurant

**Personnalité** :
- Frivole depuis qu'il n'a plus de travail
- Courageux voire téméraire
- Curieux
- Gourmand
- Aventureux

**Objectifs** :

Après plusieurs années d'économies avec sa femme, et maintenant que le couple est à la retraite, ils aimeraient changer d'air et faire un tour du monde en passant par tous les continents. Bien que munis de guides et de cartes en tout genre, Joseph aimerait une manière plus ludique et plus challengeante de découvrir des lieux plus insolites. De plus, il aime tout particulièrement battre ses propres sentiers dans la nature. 

**Frustrations** :

Les guides, bien que complets et suffisants pour découvrir les points d'intérêt remarquables d'une région, semblent trop linéaires et trop directs pour Joseph, qui souhaite vivre son voyage comme une aventure. Il aimerait découvrir des lieux moins submergés par la masse touristique, mais tout de même intéressants et recommandés par la population locale. Il aime être stimulé durant une activité, et simplement marcher en suivant une route tracée ne lui procure pas ce sentiment.

**Comportements** :

Joseph utilise fréquemment Google Maps sur son téléphone afin de se repérer quand il est vraiment perdu, ou bien pour calculer des itinéraires en voiture sur de longues distances. Il parcourt également de nombreux forums en ligne pour se renseigner sur les activités locales et les meilleurs lieux à visiter.


## Compétiteurs

Cette section présente les applications existantes œuvrant dans le même domaine d'application (ou au moins en partie) et analyse les différents points forts et points faibles par rapport à Trails of Wonder.

### Google Maps

Google Maps est l'application la plus consultée pour découvrir des activités et des points d'intérêt locaux sur la carte du monde. Il s'agit d'un incontournable pour les voyageurs.

**Points forts** :
- Application populaire et massivement utilisée
- Propose des données complètes sur des points d'intérêt en tout genre (allant de la boutique en ville au point d'observation en pleine nature)
- Pertinente à utiliser même dans des coins reculés du monde
- Propose les chemins les plus optimisés (grande efficacité et fiabilité)...

**Points faibles** :
- Application à but didactique et non ludique
- Pas de hub communautaire, ne propose que les points d'intérêts connus et référencés
- Pas de tracking (de la progression ou de la position), rendant difficile l'accompagnement
- ...Propose les chemins les plus optimisés (pas de possibilité de découverte)

### Geocaching

Geocaching est une application développée par Groundspeak Inc. et dont le but est de trouver des trésors dissimulés dans le monde, appelés des géocaches.

**Points forts** :
- Communauté de chasseurs de trésors déjà grande et active
- Déjà plusieurs milliers de géocaches disponibles
- Possibilité de demander des conseils, des astuces ou des instructions
- Voyage libre jusqu'à la géocache, sans route toute tracée

**Points faibles** : 
- Position connue de la géocache (pas de jeu d'enquête par indices successifs)
- Fonctionnalités payantes comme la pose de cache ou le fait que beaucoup de caches soient bloquées
- Pas de tracking pendant la progression (juste une notification lorsque la cache a été trouvée)

### Piste & Trésor

Piste & Trésor est une application développée par Furet Company proposant diverses randonnées, chasses au trésor, escapes game ou jeux similaires à Geocaching. Divers mini-jeux ont été développés au sein de chaque jeu de piste (reconnaissance d'image, réalité augmentée, 7 erreurs, puzzle...).

**Points forts** :
- Côté ludique mis en avant (pluralité des modes de jeux proposés)
- Grande panoplie de jeux de piste disponibles
- Jeu d'enquête progressif
- Voyage libre, sans route toute tracée, incitant à la découverte

**Points faibles** :
- Pas de tracking pendant la progression (cela se joue en local après avoir téléchargé la chasse au trésor voulue)
- Pas de création de chasse au trésor (uniquement les chasses créées par les développeurs)
- Les chasses au trésor disponibles ne couvrent que la France et la Belgique

## Spécifications techniques

L'application est codée en **Kotlin** via l'IDE **Android Studio**. Elle est compatible avec l'API **Lollipop** de Android 5.0, supportée par plus de 99% des appareils existants.