# Welcome to the demo-less wiki!
Less est un pré-processeur CSS, ce qui signifie qu'il étend le langage CSS, en ajoutant des fonctionnalités qui permettent des variables, des mixins, des fonctions et de nombreuses autres techniques qui vous permettent de rendre CSS plus maintenable, pouvant être abordable et extensible.

Moins se déroule dans Node, dans le navigateur et à l'intérieur de Rhino. Il existe également de nombreux outils tiers qui vous permettent de compiler vos fichiers et de surveiller les changements. L'éditeur en ligne est l'endroit le plus rapide pour les premières expériences avec Less.
## Utilisation côté client
Le côté client est le moyen le plus simple de démarrer et de développer avec moins d'effort, mais en production, lorsque les performances et la fiabilité sont importantes, nous vous recommandons de compiler à l'aide de node.js ou de l'un des nombreux outils tiers disponibles.

Pour commencer, liez vos feuilles de style.less avec l'attribut rel défini sur "stylesheet / less":<br>
<pre>&lt;link rel="stylesheet/less" type="text/css" href="styles.less" /&gt;</pre>
Ensuite, téléchargez less.js et incluez-le dans une balise <script> </ script> dans l'élément <head> de votre page:<br> https://raw.githubusercontent.com/less/less.js/v2.7.2/dist/less.min.js<br>
Dans votre projet ajoutez un dossier js pour y inclure le fichier less.min.js
```js
less = {
    env: "development",
    async: false,
    fileAsync: false,
    poll: 1000,
    functions: {},
    dumpLineNumbers: "comments",
    relativeUrls: false,
    rootpath: ":/a.com/"
  };
```

