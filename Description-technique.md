**Vue d'ensemble**

L'arborescence suivant (incomcomplète) présente les dossiers et fichiers importants du projet.

![Arborescene ](https://deyvesdion.fr/wiki/arbor.PNG)

Le dossier **js** contient le cœur même de l'application. Ce sont ces fichiers qui permettent de gérer entièrement la todo-list dans le fichier index.html.

Le dossier **node_modules** contient le framework de test unitaire Jasmine et contiendra, suite à la commande npm install les fichiers nécessaires au bon affichage de l'application dans le navigateur.

Le dossier **test** contient les fameux tests unitaires qui utilise Jasmine.

**Fonctionnement technique de l'application**

**Nous allons détailler les fichiers du dossier js**

* app.js : Il s'agit du fichier qui crée une nouvelle instance de tous les composants MVC requis comme « storage », « model », « template », « view » et « controller ».

* controller.js : Ce fichier est responsable de la partie contrôleur du modèle MVC. Il contient toutes les actions requises pour l'application.

* helpers.js : Ce fichier comprend des fonctions pour les interactions avec le DOM telles que des modèles de requête DOM complexes.

* model.js : Ce fichier est responsable de la partie du modèle MVC. Il contient des fonctions qui gèrent les données de l'application et toutes les choses liées au modèle.

* store.js : Ce fichier agit comme la fausse base de données de l'application. Le stockage utilise localStorage qui crée un fichier temporaire sur le PC de l'utilisateur et agit comme une fausse base de données persistante, mais en vidant le cache, cette base de données disparaîtra.

* template.js : Ce fichier contient des modèles pour les éléments de liste, les caractères d'échappement HTML et d'autres modèles DOM qui aident notre application.

* view.js : Ce fichier contient des fonctionnalités qui nous permettent d'afficher les données à l'utilisateur et de visualiser l'application.

**Nous allons détailler les fichiers du dossier node_modules**

* jasmine-core : Nous permet d'écrire des tests automatisés avec le framework de test Jasmine qui teste les fonctionnalités de notre application.

* todomvc-app-css : Ce package qui contient les styles CSS de l'application héritée de l'application TodoMVC.

* todomvc-common : Il contient les fichiers communs nécessaires pour amorcer le projet TodoMVC.

**Nous allons détailler les fichiers du dossier test**

* ControllerSpec.js : Ce fichier contient tous les tests unitaires qui ont été écrits pour cette application à l'aide de Jasmine Framework. Les tests sont écrits dans des suites, puis chaque suite contient des tests.

* SpecRunner.html : Ceci est la première page qui montre les résultats des tests automatisés qui ont été exécutés sur notre projet. Le contenu de la page est en fonction des tests écrits dans le fichier ControllerSpec.js.


**Explication d'une fonctionnalité :**

* Ajoute un Todo.

L'ajout d'un Todo fait appel au fichier controller.js

C'est dans ce fichier que les données de la base (Model) et l'affichage du site (View) seront mis en relation en fonction des actions de l'utilisateur.

Lorsque l'utilisateur ajoute un Todo, une méthode se déclanche : 'addItem' de 'controller()'

Le nouveau Todo s'enregistre dans le Local storage avec la classe Store et la méthode "save"


