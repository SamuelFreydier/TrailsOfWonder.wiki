# Evolution du concept d'application

## Prototype Alpha (20/11/2023)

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
