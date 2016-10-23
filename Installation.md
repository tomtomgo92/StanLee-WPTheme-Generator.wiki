# Generator-StanLee-WPTheme

![](http://www.docdoku.com/wp-content/uploads/2014/04/yeoman-horizontal.b2ee.gif)

Générateur [Yeoman](http://yeoman.io/) pour un thème de démarrage de WordPress (Utilisant [StanLee](https://github.com/tomtomgo92/StanLee)). Utilise Gulp](http://gulpjs.com/) et d'autres bonnes choses. Cela permet d'installer la dernière version de `StanLee` et optionnellement une configuration de Gulp prêt au développement et la production.


## Installation


##### Installer les outils `yo` et `gulp`:

```bash
npm install -g yo gulp
```


##### Installer `generator-stanlee-wptheme`:

```bash
npm install -g generator-stanlee-wptheme
```


### Exécuter


##### Créez un nouveau répertoire et aller dedans:

```bash
mkdir my-new-theme && cd $_
```


##### Exécuter `yo stanlee-wptheme`, et remplir les informations:

```bash
yo stanlee-wptheme
```


## Utilisation de Gulp

- Exécuter `gulp` pour voir les changements

- Exécuter `gulp build` pour creer un fichier de production (Vous trouverez un fichier `.zip` dans le dossier `./dist/`

- (Option) Exécuter `gulp build-clean` avant `gulp build` pour vider le dossier `./dist/`


## Utilisation de Bower

- Exécuter `bower install --save <package>` pour installer les dépendances frontend

- Exécuter `gulp wiredep` pour inclure un fichier SCSS dans `/sass/style.scss`

## Licence

[MIT](http://opensource.org/licenses/MIT)
Copyright (c) 2016 [Thomas & Mathilde]
