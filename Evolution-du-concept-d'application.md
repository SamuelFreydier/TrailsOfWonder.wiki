# Evolution du concept d'application

## Prototype Alpha (20/11/2023)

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