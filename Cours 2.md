# Cours 2 - HTML 101

## Squelette HTML5
```html
<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <title>Titre de la page...</title>
    </head>
    
    <body>
    </body>
</html>
```  
<br>

## Regles XHTML (HTML Stricte)
1. Noms de balises et d'attributs en minuscules

2. Valeurs des attributs entre guillemets

3. Tous les éléments XHTML doivent être fermés

4. Les éléments doivent être correctement imbriqués  
<br>

## Structuration du texte
- Titre: **h1**, **h2**, ..., **h6**

- Saut de ligne: **br**

- *Rupture thématique* (ligne horizontale): **hr**

- Mise en évidence: **em** (italique) et **strong** (gras)

- Liste non ordonnées (avec puces): **ul** et **li** (pour les éléments)

- *Liste ordonnées* (avec puces): **ol** et **li** (pour les éléments)

- Image: **img** *les attributs src et alt sont obligatoires*

- **Figure** et **Figcaption**
```html
<figure>
    <img src="image.jpg" alt="" />
    <figcaption>Légende associée</figcaption>
</figure>
```

- Lien: **a**
```html
<a href="http://www.w3c.org" >W3C</a>
```