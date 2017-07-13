# Welcome to the demo-less wiki!
Less est un pré-processeur CSS, ce qui signifie qu'il étend le langage CSS, en ajoutant des fonctionnalités qui permettent des variables, des mixins, des fonctions et de nombreuses autres techniques qui vous permettent de rendre CSS plus maintenable, pouvant être abordable et extensible.

Moins se déroule dans Node, dans le navigateur et à l'intérieur de Rhino. Il existe également de nombreux outils tiers qui vous permettent de compiler vos fichiers et de surveiller les changements. L'éditeur en ligne est l'endroit le plus rapide pour les premières expériences avec Less.
## Utilisation côté client
Le côté client est le moyen le plus simple de démarrer et de développer avec moins d'effort, mais en production, lorsque les performances et la fiabilité sont importantes, nous vous recommandons de compiler à l'aide de node.js ou de l'un des nombreux outils tiers disponibles.

Pour commencer, liez vos feuilles de style.less avec l'attribut rel défini sur "stylesheet / less":<br>
<pre>&lt;link rel="stylesheet/less" type="text/css" href="styles.less" /&gt;</pre>
Ensuite, téléchargez less.js et incluez-le dans une balise <script> </ script> dans l'élément <head> de votre page:<br> https://raw.githubusercontent.com/less/less.js/v2.7.2/dist/less.min.js<br>
Dans votre projet ajoutez un dossier js pour y inclure le fichier less.min.js<br>
Ajoutez le lien js dans la page html : <pre>&lt;script src="js/less.min.js" type="text/javascript"/&gt;</pre>
Dans votre éditeur html ouvrir le fichier style.less et codez les lignes suivante :<br>
```js
/*mes variables*/

@texte: 16px;
@police: 'Josefin Sans', sans-serif;
@sizeadjuste: 0.5;
@bolder: 100;
@align: center;
@boxListeSize: 500px;
@box-align: 0 auto;
@item-liste: none;
@line-h: 28px;
@decoration: none;
@color-link: #fff;
@backgorund-color: #2196F3;
@ul-padding: 0;
@mask: hidden;
@sizing: border-box;
@header: #0C3D5F;
@header-line-heignt: 60px;

/*la mise en forme less*/

body{
  font: @texte @police;
  font-size-adjust: @sizeadjuste;
  margin:0;
}

```
Pour générer le fichier style.css complier les commandes less:<br>
* Ouvrir le terminal (_Cmder, ou intégré dans Visual Studio Code_)
* Sélectionnez votre projet par la cmd : cd Desktop/votre_projet
* Exécutez la commande suivante. Exemple : lessc less/styles.less > css/styles.css
* Automatiquement votre fichier less va générer la css classique sur le dossier de destination
## Important
La structure de votre projet doit comporter : 
* un dossier racine
* un fichier html
* un repértoire js, pour le fichier less.min.js
* un répertoire less pour votre fichier style.less
* un répertoire css pour la compilation de votre fichier style.css
* le fichier style.css est générer par la compilation du code less pas besoin de créer un fichier style.css vide



