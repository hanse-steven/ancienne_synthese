# Cours 3 - Structuration

La page d'acceuil portera toujours le nom **index.html** et sera **placé à la racine du dossier du site**

Les noms de dossiers et de fichiers ne peuvent contenir que des lettres et des chiffres. Les caractères spéciaux sont à éviter et les espaces remplacés par un underscore (_)  
<br>

## Chemin Relatif

On doit parfois faire référence à un fichier du site

- Un fichier graphique
``` html
<img src="chemin_vers_fichier" alt="" >
```

- Une feuille de style (CSS)
``` html
<link rel="stylesheet" type="text/css" href="chemin_vers_fichier" >
```

- Un document HTML
``` html
<a href="chemin_vers_fichier">
```

**chemin_vers_fichiers** doit toujours être un **chemin relatif**  
<br>

## Exemple chemin relatif (1)
![chemin relatif exemple 1](cours3_exemple1.png "chemin relatif exemple 1")

Insertion dans *index.html* de l'image *brasil.gif*
``` html
<img src="images/brasil.gif" alt="carte du Brésil">
```  
<br>

## Exemple chemin relatif (2)
![chemin relatif exemple 2](cours3_exemple2.png "chemin relatif exemple 2")

Insertion dans *page01.html* de l'image *brasil.gif*
``` html
<img src="../images/brasil.gif" alt="carte du Brésil">
```
. . représente le répertoire père du répertoire courant  
<br>

## Exemple chemin relatif (3)
![chemin relatif exemple 3](cours3_exemple3.png "chemin relatif exemple 3")

Insertion dans *page01.html* d'un lien vers *page02.html*:
``` html
<a href="page02.html">
```  

Insertion dans *index.html* d'un lien vers *page01.html*:
``` html
<a href="pages/page01.html">
```

Insertion dans *page01.html* d'un lien vers *index.html*:
``` html
<a href="../index.html">
```
<br>

## Element structurels
![Element structurels ](cours3_structure.png "Element structurels")

- **div**: element de type bloc. Basiquement, toutes les balises sur la photo du dessus sont des div sur lesquels on a placé un nom pour avoir plus de sémantique.

- **span**: on y place du texte, on s'en sert quand aucune balise HTML n'existe pour appliquer le style que l'on veut. Par exemple, je veux barré juste un mot. Je vais mettre la balise **span** autour de ce mot et appliqué une propriété CSS dessus.  
<br>

## Attributs id et class

- **id="valeur"** pour "nommer" de façon univoque un élément donné 
```html
<div id="author">
<p id="copyright">
```
<span style="color:red;">on ne peut pas rencontrer deux id avec la même valeur dans la même page !</span>  
<br>

- **class="valeur"** pour indiquer qu'un élément fait partie d'un ensemble d'éléments qui possèdent une caractéristique commune
```html
<p class="remarque">
<div class="remarque">
<ul class="sousmenu">
```

