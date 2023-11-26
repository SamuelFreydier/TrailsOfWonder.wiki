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
