# Cours 4 - Introduction à CSS

## Règles CSS
```CSS
h1 {
    color: white;
    ...
}
```
- *h1* est un sélécteur
- *color* est une propriété
- *white* est une valeur de propriété
- *color: white* est une déclaration  
<br>

## Implementation dans l'HTML

1. Feuille de style embarquée
```html
<style type="text/css">
h1 {
    font-family: Arial;
    color: blue;
}
</style>
```
<span style="color:red;">C'est de la merde, fait pas ça</span> 

2. Lien vers une feuille de style externe
```html
<link rel="stylesheet" href="global.css" />
```
A placer dans le head  
<br>

## Exemple de propriété
- Aligner du texte: **text-align: <left | center | right | justify>;**

- Faire un alinéa: **text-indent: 8px;**

- Changer la police: **font-family: arial,verdana;**

- Taille de la police: **font-size: 14px;**

- Espace inter-ligne: **line-height: 150%;**

- Style de la police: **font-style: <normal | italic | oblique>;**

- Epaissir le texte: **font-weight: bold;** (une panoplie de valeur existe, va voir la doc de Mozilla)

- Changer la couleur du font d'écan: **background-color: #FFF;**

- Changer la couleur du texte: **color: #000;**  
<br>

## Box Model
![Box Model](cours4_boxmodel.png "Box Model")
- Contenu: ton contenu
- Remplissage correspond à la marge intérieur: **padding**
- Bordure: **border**
- Marge (transparente) soit la marge extérieur: **margin**  
<br>

![border](cours4_border.png "border")
![margin_padding](cours4_margin_padding.png "margin_padding")  
<br>

## Selecteur de type
```css
p {
    font-family: Arial, Helvetica, sans-serif;
}
```
On selectionne tous les paragraphes  
<br>

## Selecteur de classe
```css
p.remarque {
    font-style: italic;
    color: blue;
}
```
On selectionne tous les paragraphes ayant la classe *remarque*  
<br>

## Selecteur d'ID
```css
p#sidebar {
    color: #FFF;
}
```
On selectionne le paragraphe ayant pour ID sidebar  
<br>

## Pseudo-classes de lien
- **a:link** selectionne les liens
- **a:visited** selectionne les liens visités (un lien sur lequel l'utilisateur a déjà cliqué)
- **a:hover** selectionne les liens survolés (quand on passe le curseur dessus)
- **a:active** selectionne les liens visités qui sont l'attente d'une nouvelle page

```css
div#contenu a:hover {
    ...
}
```
On selectionne un lien survolé qui est contenu dans un div qui a pour ID contenu.  

En clair, on cherche ceci: 
```html
<div id="contenu">
    <a href="index.html">Acceuil</a>
</div>
```





