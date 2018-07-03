# Guide pour la construction des grands formats #

Nous allons voir dans ce guide les différents éléments HTML qui composent les article grands formats. 

Pour rappel, la maquette du grand format est disponible par ici (https://github.com/webcentrefrance/longformat), il vous suffit de la télécharger en cliquant sur le bouton _« Clone or download »_ puis _Download zip_.

Pour ouvrir et éditer de la manière la plus simple et la plus efficace possible le fichier __index.html__ téléchargez l'application Google Chrome Caret, que vous trouverez ici (https://chrome.google.com/webstore/detail/caret/fljalecfjciodhpcledpamjachpmelml). Lancez l'application et glissez ou ouvrez votre fichier __index.html__ directement dedans.

## Les éléments HTML ##

Les éléments qui vont vous servir pour modifier et créer votre article grand format se trouvent entre ces deux commentaire HTML :

```html	
<!-- \\\\\\\\\\\\\\\\\\\\\\\\\\ -->
<!-- \\\\ DEBUT DU CONTENU \\\\ -->
<!-- \\\\\\\\\\\\\\\\\\\\\\\\\\ -->
```
et
```html	
<!-- //////////////////////// -->
<!-- //// FIN DU CONTENU //// -->
<!-- //////////////////////// -->
```

### Et voici les différents éléments que vous avez à votre disposition, vous pouvez copier/coller ces parties de code et les modifier ensuite sur Caret ###

> Petite précision :
> Les images pleine largeur AINSI que les zones de texte commençent et se finissent toutes par une balise `<section>` qui assure la bonne mise en forme de l'ensemble. Pensez donc, pour les zones de texte surtout, à ce qu'elles commencent bien par `<section>` et se finissent par `</section>`, entre ces deux balises, vous allez pouvoir insérer les différents élements tout à fait normalement.

- __L'ajout d'image pleine largeur pour chapitrer s'intègre de cette manière :__

```html
    <!-- IMAGE PLEINE LARGEUR -->
    <section class="large1 img_container" id="chap">
      <header>
        <h1>Encore un gros titre pour un chapitre</h1>
        <h2>Et un sous-titre</h2>
      </header>
    </section>
    <!-- IMAGE PLEINE LARGEUR FIN -->
```
Vous avez la possibilité de changer le titre entre les balises `<h1>` et rajouter un sous-titre entre les balises `<h2>`. L'ajout de l'image en tant que tel se passe dans le fichier `style.css`, à retrouvez dans les [options avancées](#avancé).

- __L'ajout d'une image à l'INTÉRIEUR du texte :__

```html
      <!-- IMAGE INTEGREE A L'ARTICLE -->
      <figure>
        <img src="img/liendelimage.jpg" alt="" />
          <figcaption>Une légende pour une photo</figcaption>
      </figure>
      <!-- IMAGE INTEGREE A L'ARTICLE FIN -->
```
L'adresse de l'image est à indiquer après le `src=` et correspond au dossier local (sur votre ordinateur) et au nom de l'image que vous voulez insérer. Vous pouvez également rajouter une légende entre les balises `<figcaption>`.

- __L'ajout d'images multiples:__

```html
      <!-- IMAGES MULTIPLE INTEGREE A L'ARTICLE -->
      <figure>
        <img src="img/premiere-image.jpg" alt="" />
      </figure>
      <div class="multiple-photo">
        <figure>
          <img src="img/deuxieme-image.jpg" alt="">
          <img src="img/troisieme-image.jpg" alt="">
        </figure>
      <figcaption>Une légende pour une photo</figcaption>
      </div>
      <!-- IMAGES MULTIPLE INTEGREE A L'ARTICLE FIN -->
```

- __L'ajout d'un carrousel d'images :__

```html
      <!-- CAROUSSEL IMAGES -->
      <div class="owl-carousel">
        <div> <img src="img/IMG_2712.jpg" alt="" /> </div>
        <div> <img src="img/IMG_2927.jpg" alt="" /> </div>
        <div> <img src="img/IMG_2959.jpg" alt="" /> </div>
      </div>
      <!-- CAROUSSEL IMAGES FIN -->
```
> Bonnes pratiques concernant l'ajout d'images :
> Veillez bien à réduire la taille des photos que vous utilisez. Pour les images de début de chapitre, une largeur de 2000px est suffisante, pour les images à l'intérieur de l'article, 1000px de largeur est suffisant.
> Dernière astuce, compressez vos images à l'aide de [compressor.io](https://compressor.io/). Tout cela vise à réduire le poids des images, ce qui est primordial pour que les pages se chargent plus vite.

De la même manière que l'ajout habituel d'image, le lien de l'image est à insérer après `src=`. Rajoutez autant de lignes `<div> <img src="img/IMG_2959.jpg" alt="" /> </div>` que nécessaire.

- __Rajouter une citation interne dans le texte :__

```html
	  <!-- CITATION INTERNE AU TEXTE -->
      <div class="cita-int">
        <p>«&nbsp;Cras mattis consectetur purus sit amet fermentum. Vivamus sagittis lacus vel augue laoreet rutrum faucibus dolor auctor. Integer posuere erat a ante venenatis dapibus posuere velit aliquet. Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras justo odio, dapibus ac facilisis in, egestas eget quam.&nbsp;»</p>
      </div>
      <!-- CITATION INTERNE AU TEXTE FIN-->
```

Il vous suffit de rentrer votre texte entre les deux balises `<p>`, le code `&nbsp;` est le code HTML des espaces insécables, pratique pour éviter les guillemets orphelins.

- __Ajouter un espace de citation «relance» :__

```html
      <!-- CITATION RELANCE -->
      <blockquote class="left">
        Hey&nbsp;! Voici une citation sympa&nbsp;!
      </blockquote>
      <!-- CITATION FIN -->
```

Ici il faut juste rajouter votre texte entre les deux balises `<blockquote>`. Vous avez aussi la possibilité de ferrer cette citation à gauche ou droite de votre texte en changeant l'attribut après le `class=`. Si vous laissez `left` la citation se logera à gauche, si vous le remplacez par `right`, elle se logera à... droite !

- __Créer un encadré dans le texte :__

```html
      <!-- ENACDRE DANS L'ARTICLE -->
      <div class="encadre">
        <p>Morbi leo risus, porta ac consectetur ac, vestibulum at eros. Morbi leo risus, porta ac consectetur ac, vestibulum at eros. Donec sed odio dui. Sed posuere consectetur est at lobortis. Vestibulum id ligula porta felis euismod semper.</p>
      </div>
      <!-- ENCADRE DANS L'ARTICLE FIN -->
```

Une nouvelle fois, vous avez simplement à remplacer le texte entre les balises `<p>`, vous pouvez également créer des paragrahes en rajoutant des balises `<p>`.

- __Ajouter un lien «À lire aussi» :__

```html
      <!-- A LIRE AUSSI -->
      <div class="lireaussi">
        <p><b>À lire aussi&nbsp;:</b>&nbsp;<a href="#">Notre diaporama des fêtes de l'été</a></p>
      </div>
      <!-- A LIRE AUSSI FIN-->
```

Pour cet élément, indiquez le texte du lien entre les balises `<a href="#">` et `</a>`. Pour changer le lien vers lequel vous renvoyez, remplacez le `#` de la balise `a href` par votre lien.

- __Intégrer une vidéo YouTube :__

```html
      <!-- INTEGRATION VIDEO ARTICLE -->
      <div class="video-container">
        <iframe width="560" height="315" src="https://www.youtube.com/embed/jLAo9heXWtE" frameborder="0" allowfullscreen></iframe>
      </div>
      <!-- INTEGRATION VIDEO ARTICLE FIN -->
```

Deux solutions pour intégrer une vidéo YouTube. Vous pouvez récupérer [le code d'intégration](https://support.google.com/youtube/answer/171780?hl=fr) et remplacez le code présenté en exemple. Seconde solution, vous pouvez uniquement changer la suite de chiffres et de lettres après le `/embed/` dans le lien présent ci-dessus. Cette suite correspond au numéro de la vidéo. Vous trouverez le numéro de votre vidéo dans la barre d'adresse de votre navigateur, après le `watch?v=` quand vous êtes sur la page de la vidéo en question.

### Options avancées <a id="avancé"></a> ###

- __Changer les photos pleine largeur :__

Pour modifier les photos pleine largeur qui séquencent les chapitres, vous allez devoir ouvrir un autre fichier qui se trouve dans le dossier __CSS__ et qui se nomme __style.css__. A partir de la ligne 176, vous allez voir une suite d'attibut tel que `.large1` ou `.large2` qui correspondent à des images dans le fichier `index.html` – regardez après le `class=` dans la balise `section` des images pleine largeur.

- __Intégrer une vidéo Brightcove à la place de la vidéo YouTube :__

Dans l'appli Images, choisissez une vidéo et dans la colonne de droite cliquez sur le bouton _Copier!_ au niveau de _Balise vidéo_. Collez ensuite le code obtenu à la place des balises `iframe` (il faut bien les supprimer et les remplacer).

- __Changer le titre de la page web :__

A la ligne 6 vous trouverez une balise `<title>`, vous pouvez changer le titre de la page à cet endroit.

- __Modifier le _footer_ :__

Le footer est la partie grisée en bas de votre article grand format dans laquelle vous pouvez ajouter les auteurs ayant participé à l'article. Pour cela, modifier le texte qui se trouve entre les balises `<footer>` vers la ligne 280.

- __Créer des liens de partage :__

Par défaut, des liens de partage sont déjà créés dans le grand format, mais ils ne renvoient vers aucune page web. Ils sont visibles juste après la première image pleine largeur et à la toute fin de votre article. Pour les modifier vous devez remplacer les `|u|` qui se trouvent dans les liens de partage par l'adresse de votre article.

- __Créer un menu avec les chapitres :__

Le menu se situe entre les lignes 24 et 47. Vous pouvez le supprimer en enlevant toutes ces lignes (24 et 47 incluses). Vous pouvez modifier les titres des chapitres en changeant le texte entre les balises `<li>` et `<a>`. Vous devez les modifier à deux endroits car il y a un menu pour la version ordinateur et un pour la version mobile. 

Les menus fonctionnent avec un système d'ancre. Le lien du menu renvoie donc directement sur le chapitre correspondant. Pour que le lien renvoie vers le bon chapitre, vous allez devoir changer l'`id` des images pleine largeur que vous trouverez dans la balise `<section>`.

Exemple : 

```html
    <!-- IMAGE PLEINE LARGEUR -->
    <section class="large1 img_container" id="chap2">
      <header>
        <h1>Un gros titre pour un chapitre</h1>
      </header>
    </section>
    <!-- IMAGE PLEINE LARGEUR FIN -->
```

Ici l'`id` est `chap2` donc il correspond au chapitre 2 de votre menu qui porte l'attribut `href="#chap2"`.

Et voilà !
