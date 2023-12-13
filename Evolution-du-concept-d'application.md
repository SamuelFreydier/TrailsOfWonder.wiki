# Evolution du concept d'application

## Journal de conception du Prototype Alpha (20/11/2023)

Le prototype alpha comporte l'ensemble des fonctionnalités clé de l'application : l'authentification, la localisation, la création d'une chasse au trésor (avec configuration des indices), la participation à une chasse au trésor (avec révélation progressive des indices), la page de profil permettant d'éditer ses chasses, et un système de commentaires pour les chasses publiées. En revanche, des problématiques d'ergonomie et d'utilisabilité ont été soulevées et seront explorées dans les prochaines semaines, notamment en réponse à un test d'utilisabilité que nous avons réalisé (à venir).

Lors de la réalisation du prototype alpha, nous avons pu constater les lacunes (ou à minima, les points d'amélioration) de certaines de nos idées initiales et avons pris l'initiative de les modifier directement dans l'implémentation. Ci-dessous sont décrits les changements les plus majeurs que nous avons effectués.

### Page d'accueil et barre de navigation

Initialement, notre concept comportait une page d'accueil composée de boutons redirigeant l'utilisateur vers les pages principales de l'application (création de chasses, lancement d'une chasse, profil). Nous n'avions prévu aucune barre de navigation.
Cependant, notre application exige une certaine fluidité de navigation entre les pages, pour des utilisateurs souhaitant marcher entre plusieurs points d'intérêt, dégainer son téléphone rapidement pour effectuer une ou deux actions, puis le ranger et poursuivre son chemin. Nous voulons que cette étape intermédiaire soit la plus rapide et pratique possible, et cela passe par une réduction du nombre de clics afin d'accéder aux informations utiles de l'application. De plus, nous avons découvert que l'implémentation d'une barre n'était guère compliquée en Kotlin. Nous avons décidé de placer cette barre en bas pour des questions d'ergonomie (la barre étant alors plus accessible avec le pouce). La barre de navigation comporte 3 boutons : 

- L'accueil, qui est également la page de lancement d'une chasse.

- La page de création d'une nouvelle chasse.

- Le profil de l'utilisateur.

Concept initial de la page d'accueil : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/50cb6b8c-f48e-41eb-a7f4-6146cc133a46)

Evolution du concept (capture d'écran de la page d'accueil qui est également la page de lancement de chasse) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/f9782c00-2990-4d23-b2d0-49a6b62234e8)

### Connexion obligatoire

Initialement, nous avions décidé dans notre concept de permettre aux utilisateurs de participer à des chasses au trésor sans les obliger à se connecter via un compte (un mode "Guest"). Ce n'était que lors de la création d'une chasse qu'il aurait été nécessaire de se connecter.

Finalement, nous avons opté pour une connexion obligatoire de tous les utilisateurs. Si une personne lance l'application sans être connectée au préalable, elle sera redirigée vers la page de Login (ou d'inscription). Cela a plusieurs avantages et permet de résoudre plusieurs problématiques qui nous auraient posées problème autrement : 

- Nous n'avons que trop sous-estimé la question de la sécurité dans la conception de notre application. Que se passerait-il si un utilisateur lançait une chasse et qu'un incident dramatique survenait sur les lieux de la chasse ? Il serait nécessaire d'avoir accès aux données de son compte, au moins à son adresse mail, ne serait-ce que pour aider les autorités. De plus, nous ne sommes pas experts en législation, mais nous nous sommes doutés que garantir l'anonymat d'un utilisateur en zone interdite n'était pas la bonne chose à faire. Ce n'est qu'une première étape bien sûr, et dans une version finale et idéale de l'application, il faudrait mettre en place des mesures d'identification plus strictes que seulement l'adresse mail, mais l'obligation du login est une première étape.

- En termes d'implémentation avec Firebase, il était beaucoup plus aisé de gérer deux états (utilisateur non connecté et utilisateur connecté), pris en charge par Firebase Auth. Un état intermédiaire aurait accru la complexité de l'application, d'une part en termes de développement, mais également pour un nouvel utilisateur (des questionnements émergeraient comme : "est-ce que les données de ma chasse sont conservées en mode Guest ou non ?"). De plus, nous avons géré les chasses dans Firestore de telle manière à ce qu'une nouvelle chasse "OngoingHunt" soit associée à l'utilisateur lorsqu'il y participe. Nous gérons ainsi toutes les chasses à distance sur une même base Firestore au lieu de faire un mélange Firestore/Base de données locale.

En termes d'évolution, aucune page n'a été modifiée, en revanche l'utilisateur est automatiquement redirigé vers la page de Login s'il n'est pas connecté ou s'il se déconnecte.

### Configuration des indices d'une chasse

Auparavant, lorsqu'un utilisateur souhaitait créer une chasse, il devait configurer les indices un à un dans l'ordre, sans jamais revenir au récapitulatif des indices. Ce n'est que lorsqu'il souhaitait éditer la chasse après coup qu'il avait accès à la liste des indices de sa chasse et qu'il pouvait changer leur ordre. De plus, il était obligé d'ajouter des indices jusqu'à l'indice labellisé "Dernier indice". Nous trouvions cette approche un peu bancale et manquant grandement de flexibilité.

À présent, lors du clic sur le bouton de configuration des indices, l'utilisateur arrive directement sur la page récapitulatif des indices (vide initialement), et clique sur le bouton "+" pour ajouter un nouvel indice dès qu'il le souhaite. Dès qu'un indice est ajouté, l'utilisateur est redirigé sur le récapitulatif des indices. Il n'a pas besoin de spécifier quel indice est le dernier car il n'a pas besoin de cette indication pour mettre un terme à la configuration. Le dernier indice est donc naturellement le dernier de la liste et peut changer selon les réagencements de l'utilisateur. De plus, cette approche permet à l'utilisateur de créer sa chasse un jour sans créer d'indices, et de les ajouter progressivement à sa convenance dans le mode édition de la chasse.

Il s'agit donc avant tout d'une amélioration pour les organisateurs des événements, qui peuvent initialiser les métadonnées de leur chasse tout en laissant une liste vierge d'indices, et les ajouter plus tard quand ils auront le temps, sans les induire en erreur avec un bouton "Dernier indice" qui importe peu étant donné que le dernier indice sera toujours le dernier de la liste. La création de chasse est alors moins confusante et plus permissive.

Concept initial 1/2 (page de configuration d'un indice, sur laquelle on atterrit dès que l'on clique sur la configuration des indices quand on crée une chasse) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/1ddec593-ce80-4c1e-a42b-a64137663c1b)

Concept initial 2/2 (configuration des informations de l'indice, dont le bouton "Dernier indice" pour arrêter la configuration) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/23e6cab6-5e46-4291-9108-805125ec1ad0)

Evolution du concept 1/4 (page récapitulatif des indices comme dans le mode édition) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/d20c6ab8-0215-4d52-909a-db63094b8202)

Evolution du concept 2/4 (page de configuration de la position de l'indice) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/f2b43708-be20-4859-b8e9-a3e44674e782)

Evolution du concept 3/4 (page de configuration des informations de l'indice sans le "Dernier indice" superflu) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/3215dc94-7f04-4aee-9254-3b01bf77aa99)

Evolution du concept 4/4 (page récapitulatif des indices avec l'indice nouvellement ajouté et la possibilité de s'arrêter ici) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/ec64447b-4c6b-4e05-9994-6e8360ccf280)

## Journal de conception final (12/12/2023)

### Tests d'utilisabilité

#### Objectifs et méthodologie utilisée

Le lundi 20 novembre 2023, nous avons effectué des tests d'utilisabilité en cours de Programmation de Plateformes Mobiles auprès d'autres étudiants. L'objectif était d'avoir un retour critique sur la facilité d'utilisation de l'application et l'aisance avec laquelle les utilisateurs accompliraient des tâches spécifiques. Nous voulions également découvrir des points de blocage potentiels que nous n'aurions pas envisagés (fonctionnalités difficiles d'accès, peu claires, entraînant un taux d'erreur notable), prendre compte du ressenti de l'utilisateur et recueillir des suggestions pour adapter l'application aux besoins de l'utilisateur, dans le cadre d'une conception centrée sur l'utilisateur.

Nous avons donc effectué une préparation du test en amont, en établissant les tâches à réaliser pour chaque participant, les différents formulaires à soumettre aux utilisateurs, ainsi que les différents points d'observation pertinents.

Nous avons donc mesuré le temps mis pour réaliser les tâches demandées, le taux de succès, et le nombre de fois que de l'aide a été demandée.

Nous avons utilisé des méthodes reconnues pour recueillir le retour critique de chaque utilisateur.

Pour chaque tâche terminée, le SEQ (Single Ease Question) est adressé à l'utilisateur :

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/3e202ccc-7905-48ca-98da-cf2a983daab8)

Une fois que l'utilisateur a fini de tester l'application, nous lui demandons de remplir le questionnaire SUS (System Usability Scale) constitué de 10 questions notées de 1 à 5, toutes basées sur le ressenti de l'utilisateur vis-à-vis de l'application.

Malheureusement nous n'avons pu faire tester l'application qu'à 4 participants par manque de temps.

Il est important de noter que les tests ont été réalisés sur émulateur et sans clavier. Les participants ont donc pris plus de temps à remplir des champs de texte en cliquant à la souris sur les touches du clavier virtuel de l'émulateur.

#### Résultats bruts

Voici le résultat du SEQ pour chaque tâche que nous avons faite tester. L'échelle va de 0 (très difficile) à 6 (très facile). Nous affichons la moyenne de ces résultats. Pour chaque tâche, on retrouve également la moyenne du temps mis pour son accomplissement, le taux de réussite et le nombre de fois que de l'aide a été requise. :

- **Créer un compte** => 4.75/6 (un peu facile / facile) ; Temps mis : 1 min 02 sec ; Taux de réussite : 100% ; Demandes d'aide : 0
- **Créer une chasse** => 4/6 (un peu facile) ; Temps mis : 1 min 48 sec ; Taux de réussite : 100% ; Demandes d'aide : 0
- **Ajouter des indices** => 5/6 (facile) ; Temps mis : 42 sec ; Taux de réussite : 100% ; Demandes d'aide : 0
- **Editer une chasse** => 5.5/6 (facile / très facile) ; Temps mis : 5 sec pour trouver (après ça le processus est similaire à la création) ; Taux de réussite : 100% ; Demandes d'aide : 0
- **Publier une chasse** => 4.75/6 (un peu facile / facile) ; Temps mis : 5 sec pour trouver le bouton ; Taux de réussite : 100% ; Demandes d'aide : 1
- **Participer à une chasse** => 2.75/6 (un peu difficile / neutre) ; Temps mis : 2 min 27 sec ; Taux de réussite : 50% ; Demandes d'aide : 2
- **Laisser un commentaire sur une chasse** => 6/6 (très facile) ; Temps mis : 27 sec ; Taux de réussite : 100% ; Demandes d'aide : 0
- **Se déconnecter et se reconnecter** => 5.5/6 (facile / très facile) ; Temps mis : 52 sec ; Taux de réussite : 100% ; Demandes d'aide : 0

De plus, nous avons des résultats au questionnaire SUS de 95, 90, 90 et 75 pour une moyenne de 87.5/100.

#### Analyse des résultats et problèmes identifiés

Les problèmes les plus critiques ont été identifiés lors de la participation à une chasse. Il s'agit de la tâche où les participants ont eu le plus de difficulté. Comme il s'agit d'une fonctionnalité clé de l'application, ces problèmes sont particulièrement critiques, les voici : 

- [CRITIQUE] Sur la page de recherche d'indices, il n'est pas clair que l'utilisateur doit se déplacer à l'indice puis le valider en cliquant sur "Valider la position". De plus, le bouton manque de visibilité (+ le jour des tests, nous avions oublié d'afficher le premier indice qui permet de donner les premières indications de la chasse courante). **Solution** : Rendre le bouton plus visible, indiquer à l'utilisateur clairement qu'il doit se déplacer.
- [CRITIQUE] Si l'utilisateur quitte l'application ou revient sur la page d'accueil alors qu'il participe à une chasse, il ne peut pas reprendre la chasse en cours. **Solution** : Sur la page de profil, ajouter un onglet affichant les chasses qui n'ont pas été terminées, et permettant alors de les reprendre.
- [IMPORTANT] Sur la page d'accueil, les tags personnalisés ne sont pas pratiques à utiliser, et le filtrage est sensible à la casse. **Solution** : Rendre les tags prédéfinis et cliquables via un composant Chip, et rendre le filtrage texte non sensible à la casse. Lors de la création d'une chasse, l'ajout de tags se fait également en sélectionnant des Chips cliquables.

Nos utilisateurs ont également été confus sur plusieurs aspects de la création de chasse : 
- [IMPORTANT] La différence n'est pas claire entre les boutons Sauvegarder et Publier, ce qui induit une confusion chez l'utilisateur. **Solution** : Avoir un paramètre de visibilité configurable sur la page de création/édition de la chasse, et ainsi supprimer le bouton Publier.
- [MINEUR] Il n'est pas clair que le bouton Indices permet de rajouter des indices. **Solution** : Renommer le texte du bouton en "Ajouter Indices".

Les changements apportés dans l'implémentation sont décrits plus en détails dans la partie suivante : [Changements mis en place](https://github.com/SamuelFreydier/TrailsOfWonder/wiki/Evolution-du-concept-d'application#changements-mis-en-place).

### Changements mis en place

#### Page de recherches d'indices

Conformément au retour du test d'utilisabilité, nous avons ajouté un texte en italique entre les indices trouvés et le bouton de validation de position, pour indiquer à l'utilisateur qu'il doit se déplacer physiquement avant de valider sa position. Le bouton est également plus visible et le premier indice s'affiche correctement (il permet d'initier la chasse avec les premières indications). Cela devrait aider les nouveaux utilisateurs de l'application à participer à la chasse sans se prendre la tête et subir une frustration qu'ils n'auraient certainement pas envie de ressentir lors d'un événement compétitif, ou lors de vacances qui ont pour but de les détendre.

Page de recherche d'indices au commencement de la chasse (Prototype) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/7f5aa7cc-9b4d-4756-ab03-35202ef8330c)

Page de recherche d'indices au commencement de la chasse (Evolution) :

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/0ab09391-1313-45e2-b190-af8e8e044073)

#### Onglet des chasses en cours

Sur la version prototype de l'application, l'utilisateur n'avait accès sur son profil qu'aux chasses qu'il avait créées. Il lui était donc impossible de reprendre une chasse à laquelle il avait commencé à participer. Cet élément constituerait sûrement une des plus grandes frustrations pour un utilisateur. On peut facilement imaginer qu'en situation réelle, l'utilisateur ferme son application, parcourt un grand nombre de kilomètres en forêt, et découvre avec stupéfaction qu'il n'a aucun moyen de revenir à sa progression actuelle pour la chasse qu'il a lancée. Nous avons donc séparé la page profil en deux onglets, représentant respectivement les chasses créées et les chasses en cours. L'utilisateur peut ainsi reprendre ses chasses et ne jamais craindre de fermer son application par inadvertance. Il pourra continuer son événement ou sa balade en toute sérénité.

Page de profil avec uniquement l'onglet des chasses créées (Prototype) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/b3489532-ce50-4233-a01f-6aa4dfb46812)

Page de profil avec l'onglet des chasses en cours (Evolution) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/0ee5ca33-0391-4e9f-bca8-e0b7b486f474)

#### Tags prédéfinis et filtrage insensible à la casse

Auparavant, le créateur de la chasse pouvait écrire n'importe quel tag personnalisé sur la page de création. De la même manière, il était possible de filtrer les chasses par tag sur la page d'accueil en écrivant les tags voulus. Cela engendrait plus de chaos que nécessaire et n'aidait pas vraiment à filtrer les chasses. En effet, la présence d'une infinité de tags potentiels différents ne rendait pas ce système si différent d'une barre de recherche. A présent, le créateur de la chasse ne peut sélectionner que parmi des tags prédéfinis par l'application, tags que l'on peut retrouver sur la page d'accueil, et qui permettent de restreindre les chasses de façon plus rigoureuse et efficace lors du filtrage. Nous avons également fait en sorte que le filtrage par recherche soit insensible à la casse, ce qui n'a pas été difficile à modifier. Désormais, nous évitons à l'utilisateur des questionnements qui pourraient le perturber et générer du bruit non nécessaire dans son esprit. Il n'a pas à se poser de questions entre deux barres de recherche similaires, et peut simplement écrire dans la barre de recherches, et cliquer sur les différents Chips pour complémenter cette recherche.

Page de création de chasse avec tags personnalisés (Prototype) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/4a9a20e2-3cb8-4edd-883e-083fbb675d22)

Page de création de chasse avec tags prédéfinis (Evolution) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/61268e3c-b3c7-439a-80b7-eab92458f580)

Page d'accueil avec filtrage par recherche de tags (Prototype) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/e12b7c32-5734-4837-8c18-14b136bf5a18)

Page d'accueil avec filtrage par tags prédéfinis (Evolution) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/41e06338-74b2-45bd-a1d6-055b396644e3)

#### Confusion entre Sauvegarde et Publication

Sur la version précédente de l'application, et lors de la création/édition d'une chasse, l'utilisateur avait le choix entre Sauvegarder la chasse (les informations sont mises à jour) et Publier la chasse (sauvegarde + la chasse est publiée donc visible par les autres utilisateurs sur la page d'accueil). Nous avons découvert grâce au test que les deux fonctionnalités étaient trop proches pour que cela soit pertinent de les séparer en deux boutons. Cela engendrait là aussi une confusion sans précédent ("est-ce que publier sauvegarde bien ma chasse ?", "est-ce que je peux à nouveau rendre privée ma chasse ?"). Nous avons donc décidé de n'avoir qu'un seul bouton terminal, le bouton "Sauvegarder", qui a toujours le même but qu'avant. Un paramètre a été ajouté au-dessus des boutons, un Switch permettant de choisir la visibilité de la chasse (publique ou privée), et qui fait office de substitut à la publication lorsque la chasse est publique. Cela donne plus de contrôle aux utilisateurs, une rétroaction visuelle instantanée de leur choix grâce au Switch, et une seule option pour confirmer leurs modifications. Là encore, cela évite une frustration inutile qui aurait fait cogiter les nouveaux utilisateurs.

Page de création/édition de chasse avec boutons de Sauvegarde et de Publication (Prototype) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/8640e41c-ec76-4a20-8a78-534eb96c441e)

Page de création/édition de chasse avec le Switch de visibilité activé (Evolution) : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/77d21e44-32e9-44c9-9f58-2791a7ded9b3)

#### Bouton Ajouter Indices

Comme cela avait été demandé, nous avons modifié le texte du bouton "Indices" en "Ajouter Indices" pour mieux refléter son utilité et éviter là encore une réflexion inutile pour l'utilisateur. La modification est directement visible sur les deux dernières captures d'écran, dans la partie [Confusion entre Sauvegarde et Publication](https://github.com/SamuelFreydier/TrailsOfWonder/wiki/Evolution-du-concept-d'application#confusion-entre-sauvegarde-et-publication).

### Fonctionnalités

Enfin, faisons un tour d'horizon et un résumé des fonctionnalités présentes de l'application, incluant les technologies utilisées.

#### Activité, architecture et navigation

L'intégralité de l'application est développée en Kotlin avec Jetpack Compose et est régie par une seule activité (MainActivity) dont le rôle est principalement de lancer la fonction Compose "TrailsOfWonderApp" qui contient un NavHost. Ce dernier permet de centraliser la navigation entre les pages et les routes de l'application. Il permet également de rajouter aisément une barre de navigation qui sera présente sur plusieurs pages. Chaque page dispose de son propre fichier Kotlin et de sa propre fonction Compose, ainsi que d'autres fonctions spécifiquement utiles à cette page. Voici un aperçu de nos fichiers dans le package 'ui' : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/8ea60f5f-62a9-4b6e-a6b7-8eb8ad2123d3)

#### Authentification

Afin d'accéder au cœur de l'application, l'utilisateur est obligé de s'inscrire/se connecter via un compte. L'intégralité du processus a été facilité par Firebase Authentication, et permet même aux utilisateurs de configurer un nouveau mot de passe par mail s'ils l'ont perdu.

#### Création de chasse au trésor

L'utilisateur peut aller sur la page de création et dans un premier temps renseigner les informations principales de la chasse qu'il souhaite créer. Il peut lui attribuer un nom, une localisation, une difficulté, un temps estimé pour la finir, des tags et décider de la rendre publique ou non. Une fois qu'il a terminé, il peut ajouter des indices, sauvegarder la chasse ou la supprimer. S'il décide d'ajouter des indices, il est redirigé sur une page récapitulative de tous les indices qu'il a configurés (vide la première fois). En cliquant sur le bouton d'ajout, il est redirigé sur une carte Google Maps indiquant sa position avec un bouton "Valider", pour poser l'indice à sa position actuelle. Il peut ensuite renseigner des informations sur l'indice (nom, description, mot de passe) puis valider. L'indice sera alors ajouté à la page récapitulative des indices, où il pourra l'éditer, le supprimer, ou changer l'ordre des différents indices les uns entre les autres.
Afin de stocker les chasses au trésor et les indices, nous avons opté pour Firestore Database, une base de données NoSQL sous la forme de documents et de collections, fournie par la plateforme Firebase. Pour l'intégration Google Maps et la récupération de la localisation, nous avons utilisé les services Google de localisation. La récupération de la position actuelle se configure à l'aide d'un FusedLocationProviderClient, d'un locationCallback permettant de mettre à jour la variable dans le code, et d'une locationRequest permettant de spécifier les intervalles de mise à jour, ou la distance minimale requise... Ces requêtes sont lancées ou stoppées selon l'état de l'activité (onResume, onPause).

#### Participation à une chasse au trésor

Sur la page d'accueil, l'utilisateur peut défiler parmi toutes les chasses disponibles au grand public (accessibles depuis Firestore) et filtrer sa recherche via une barre de recherche et une sélection de tags souhaités. En cliquant sur une chasse, il arrive sur la page descriptive, avec toutes les informations nécessaires, ainsi que des commentaires laissés par les autres utilisateurs. C'est ici qu'il peut ajouter un commentaire également s'il le souhaite (les commentaires sont stockés sur Firestore). Il peut ensuite commencer la chasse. Il sera alors redirigé vers la page de création d'équipe, où il pourra donner un nom à son équipe et ajouter des membres. Cette page est cependant facultative et il peut directement lancer la chasse s'il le souhaite. Au lancement, cela crée une chasse en cours (stockée sur Firestore) et il arrive sur la page des indices trouvés, où le premier indice lui est dévoilé directement. Il doit alors se déplacer au bon endroit et cliquer sur "Valider la position", à la suite de quoi le prochain indice sera débloqué ou non. Lorsque tous les indices sont débloqués, l'utilisateur a gagné la chasse au trésor et est amené sur une page de victoire lui indiquant le temps qu'il a mis pour finir la chasse.

#### Page de profil

La page de profil de l'utilisateur lui permet de voir toutes les chasses qu'il a créées et de les éditer. En allant sur un autre onglet, il peut accéder à toutes les chasses auxquelles il participe mais qu'il n'a pas terminées, et peut les reprendre, ou bien communiquer avec le créateur de la chasse via un chat (les messages sont stockés sur Firestore). Enfin, il peut accéder à une page de paramètres en cliquant sur l'engrenage, qui pour l'instant ne lui permet que de se déconnecter.

#### Mapping Firestore/Application

Afin de sérialiser les données de notre application jusqu'à Firestore (ou de les désérialiser depuis Firestore jusqu'à l'application), nous utilisons des data class dans des fichiers Kotlin bien spécifiques. Voici les fichiers que nous avons dans le package database : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/e0b06ba6-6d70-468e-9cab-9281e80fe8c1)

Voici par exemple la classe permettant de représenter une chasse en cours : 

![image](https://github.com/SamuelFreydier/TrailsOfWonder/assets/66027114/848a230b-ab9d-454f-bcb1-2916e3f9ff1c)

C'est également dans ces fichiers que nous définissons les fonctions effectuant les requêtes sur Firestore (CRUD).

#### Résumé des ajouts depuis le prototype alpha

Voici une liste des changements qui ont été effectués entre la présentation du prototype alpha et la version finale : 

- Les tags sont passés de personnalisés à prédéfinis sous forme de composants Chip
- Page des indices trouvés beaucoup plus utilisable, avec affichage du premier indice et indications pour l'utilisateur.
- Ajout d'une page de victoire indiquant le temps mis pour la chasse.
- Suppression du bouton de publication au profit d'un Switch de visibilité.
- Ajout du chat avec le créateur de la chasse.
- Ajout d'un onglet sur le profil pour reprendre les chasses en cours.
- Modification du bouton 'Indices' en 'Ajouter Indices'
- Homogénéisation des couleurs et de l'esthétique. 