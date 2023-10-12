# Trails of Wonder

Trails of Wonder est une **application mobile** sur laquelle des utilisateurs peuvent **créer des chasses au trésor** de toutes pièces puis les **partager** à leurs amis ou à la communauté via un hub. L'application permet ensuite à ces derniers de **participer** aux chasses étape par étape, tout en étant guidés par l'application.

## Public cible

L'application s'adresse d'une part aux voyageurs et amateurs de randonnée, pouvant se servir de cet outil comme d'un guide de voyage, tout comme aux organisateurs d'activités en plein air (associations étudiantes, colonies, écoles), profitant de l'application pour les assister dans leur tâche.

Vous pouvez consulter les [proto-personas](https://github.com/SamuelFreydier/TrailsOfWonder/wiki/Proto%E2%80%90personas) pour avoir une meilleure représentation du public cible.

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