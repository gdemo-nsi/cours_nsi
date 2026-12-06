# <font color="navy">**Vous allez créer un site web !**</font>

!!! tip "&rarr; Rendez-vous sur l'activité Capytale : **[https://capytale2.ac-paris.fr/web/c/ef3c-13404837/mln](https://capytale2.ac-paris.fr/web/c/ef3c-13404837/mln){: target="_blank"}**"
    

L'interface présente :  


- à **gauche**, l'éditeur de fichiers (les fichiers `index.html` et `style.css` y sont ouverts) ;
- à **droite**, l'**aperçu** de la page web.

![interface](data/capy_web.png)

!!!tip "**<font color="navy">Le principe</font>** :heart:"

    Un site web est fait de **deux langages** qui travaillent ensemble :  
    - le **HTML** décrit le **contenu** de la page (titres, paragraphes, images, liens) : c'est le **fond**   
    - le **CSS** décrit son **apparence** (couleurs, tailles, polices) : c'est la **forme**  
---

## **1. Les bases du HTML**

Une page web est écrite avec des **balises**. Une balise s'ouvre avec `<balise>` et se ferme avec `</balise>`.  
Le contenu se place **entre les deux**.

<u>Exemple :</u> pour afficher un paragraphe, on écrit :

```html
<p>Bonjour tout le monde</p>
```

Toute page HTML a la même structure (l'en-tête):

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <link rel="stylesheet" href="style.css">
  <title>Titre de la page</title>
</head>
<body>

</body>
</html>
```

- La partie `<head>` contient des informations sur la page (son titre, le fichier de style…).
- La partie `<body>` contient ce qui s'affiche : **c'est ici que vous écrirez votre site**.

---

### <font color="green">Exercice 1 — Modifier le titre de la page (facile)</font>

La balise `<title>Titre de la page</title>` donne un titre à la page : il s'affiche dans l'**onglet** du navigateur.

✍️ Dans `index.html`, modifiez le titre de la page pour qu'il devienne : `Site de prenom_nom_classe` (en remplaçant `prenom_nom_classe` par vos nom et prénom).

---

### <font color="green">Exercice 2 — Un titre et des sous-titres (facile)</font>

Les balises `<h1>`, `<h2>`, `<h3>` permettent d'écrire des titres : `<h1>` est le **titre principal**, `<h2>` un **sous-titre**, `<h3>` un **sous-sous-titre**, etc.

<u>Exemple :</u>

```html
<h1>Mes animaux préférés</h1>
<h2>Le chat</h2>
```

✍️ Dans la balise `<body>` de `index.html`, ajoutez :  
- 1 titre : `Les langages étudiés en SNT`  
- 3 sous-titres : `Le python`, `Le HTML`, `Le CSS`  

---

### <font color="green">Exercice 3 — Des paragraphes (facile)</font>

La balise `<p>Votre texte ici</p>` ajoute un **paragraphe** de texte.

<u>Exemple :</u>

```html
<h2>Le chat</h2>
<p>Le chat est un animal domestique.</p>
```

✍️ Ajoutez un paragraphe **sous chaque sous-titre** :

1. Pour le Python : « On fait du python pour manipuler des images et explorer les bases de la programmation. »
2. Pour le HTML : « Le HTML (HyperText Markup Language) est le langage dans lequel sont écrites les pages web. »
3. Pour le CSS : « Le CSS (Cascading Style Sheets) est le langage qui permet de modifier l'esthétique d'une page web. On dit souvent que le HTML s'occupe du fond, tandis que le CSS s'occupe de la forme. »

*Résultat attendu :* la page doit s'afficher dans cet ordre :

```
Les langages étudiés en SNT        (titre)
  Le python                        (sous-titre)
    On fait du python pour ...     (paragraphe)
  Le HTML                          (sous-titre)
    Le HTML (HyperText ...         (paragraphe)
  Le CSS                           (sous-titre)
    Le CSS (Cascading ...          (paragraphe)
```

![ex3](data/ex3.png){: .center width=70%}

---

## **2. Les liens et les images**

Le web est un **ensemble de pages reliées entre elles** par des **liens hypertextes**. Une page peut aussi contenir des images.

!!! tip "**<font color="navy">Un lien hypertexte</font>** :heart:"

    La balise `<a>` crée un lien cliquable.

<u>Exemple :</u>

```html
<a href="https://fr.wikipedia.org">Aller sur Wikipédia</a>
```

- `<a ...>` et `</a>` : ouverture et fermeture de la balise ;
- `href="..."` : l'**adresse** de la page vers laquelle le lien renvoie (toujours entre guillemets) ;
- `Aller sur Wikipédia` : le **texte cliquable**.

!!! tip "**<font color="navy">Une image</font> :heart: **"

    La balise `<img>` insère une image. Elle n'a pas de balise fermante.

<u>Exemple :</u>

```html
<img src="https://liens_vers_image_de_chat.png" alt="Un chat" width="200">
```

- `src` : l'adresse de l'image, soit son adresse sur Internet (clic droit sur l'image → *Copier l'adresse de l'image*), soit le nom d'un fichier que vous avez importé dans l'éditeur (m'appeler pour que je vous montre)
- `alt` : un texte qui décrit l'image (utile si elle ne s'affiche pas)
- `width` : la **largeur** de l'image en pixels (`height` pour la **hauteur**)

---

### <font color="gold">Exercice 4 — Un lien vers une documentation (facile - moyen)</font>

✍️ Dans `index.html`, ajoutez **sous le paragraphe sur le HTML** un lien vers une **documentation du langage HTML**, que vous trouverez en faisant des recherches en ligne.

---

### <font color="gold">Exercice 5 — Le logo de Python (facile - moyen)</font>

✍️ Ajoutez **sous le paragraphe sur le Python** le **logo de Python** (pas le serpent, le langage !). Réglez sa largeur pour qu'il ne prenne pas toute la page.

---

### <font color="darkorange">Exercice 6 — Une image cliquable (moyen)</font>

Une image peut servir de lien : il suffit de la placer **à l'intérieur** de la balise `<a>`, à la place du texte cliquable.

✍️ Ajoutez **en bas de page** une image de votre choix qui, lorsqu'on clique dessus, renvoie vers un site de votre choix.

??? success "Aide exercice 6"
    ```html
    <a href="https://fr.wikipedia.org">
      <img src="https://liens_vers_image_de_chat.png" alt="wikipedia" width="150">
    </a>
    ```

**Aide :** la balise `<img>` est placée **entre** `<a ...>` et `</a>`, à l'endroit où l'on mettait le texte cliquable. Le lien se règle toujours avec `href`.
???

---

## 3. Mettre en forme avec le CSS

Le **CSS** se trouve dans le fichier `style.css` (il est vide pour l'instant). Il est composé de **règles** :

```css
sélecteur {
  propriété: valeur;
  autre-propriété: valeur;
}
```

- le **sélecteur** indique **quelles balises** sont modifiées (`p` pour les paragraphes, `h1` pour le titre principal, etc.)
- chaque ligne entre les accolades modifie **une propriété**, et se termine par `;`

<u>Exemple :</u> cette règle colore **tous** les paragraphes en vert :

```css
p {
  color: green;
}
```

Voici quelques propriétés utiles :

| Propriété | Rôle | Exemples de valeurs |
|---|---|---|
| `font-size` | taille du texte | `20px` |
| `font-family` | police de caractères | `Arial`, `Georgia`, `Helvetica` |
| `font-weight` | épaisseur | `normal`, `bold` (gras) |
| `font-style` | style | `normal`, `italic` (italique) |
| `color` | couleur du texte | `red`, `blue`, `gray` |

---

### <font color="green">Exercice 7 — Mettre en forme le titre (facile)</font>

Le titre principal est dans une balise `<h1>`. Pour le modifier, il faut une règle qui commence par `h1`.

✍️ 1. Dans `style.css`, recopiez la règle suivante :

```css
h1 {
  font-size: 32px;
  font-weight: normal;
  font-family: Georgia;
  color: blue;
}
```

![ex7](data/ex7.png){: .center width=70%}

---

### <font color="darkorange">Exercice 8 — Mettre en forme les sous-titres et les paragraphes (moyen)</font>

✍️ 1. Ajoutez dans `style.css` une règle pour `h2`, afin que les **sous-titres** aient :  
- une taille de 16 pixels,  
- la police Helvetica,  
- une écriture en **gras**,  
- la couleur rouge.  

✍️ 2. Ajoutez une règle pour `p`, afin que les **paragraphes** aient :  
- une taille de 20 pixels,  
- la police Arial.  


??? success "Correction Exercice 8"
    ```css
    h2 {
      font-size: 16px;
      font-family: Helvetica;
      font-weight: bold;
      color: red;
    }

    p {
      font-size: 20px;
      font-family: Arial;
    }
    ```
---

!!! tip "**<font color="navy">Les classes</font> :heart:**"

    Parfois, on veut mettre en forme **un seul paragraphe** sans changer les autres. On lui donne alors un **nom de classe** avec l'attribut `class` :

    ```html
    <p class="remarque">Un paragraphe particulier</p>
    ```

    Dans le CSS, on cible cette classe avec un **point** devant son nom :

    ```css
    .remarque {
      color: orange;
    }
    ```

    Seul le paragraphe qui a `class="remarque"` devient orange ; les autres paragraphes ne changent pas.

---

### <font color="gold">Exercice 9 — Une citation (facile - moyen)</font>

✍️ Dans `index.html`, **sous le titre `<h1>`**, ajoutez deux nouveaux paragraphes :

1. un paragraphe de classe `citation`, qui contient :
   « Everybody should learn how to program, because it teaches you how to think by yourself. »
2. juste en dessous, un paragraphe de classe `auteur`, qui contient :
   « Steve Jobs. »

??? success "Correction Exercice 9"
    ```html
    <h1>Les langages étudiés en SNT</h1>
    <p class="citation">Everybody should learn how to program, because it teaches you how to think by yourself.</p>
    <p class="auteur">Steve Jobs.</p>
    ```

---

### <font color="darkorange">Exercice 10 — Mettre en forme la citation (moyen)</font>

✍️ 1. Dans `style.css`, ajoutez la règle suivante, qui met en forme la classe `citation` :

```css
.citation {
  color: gray;
  font-style: italic;
  font-family: Helvetica;
  font-size: 22px;
}
```

✍️ 2. Ajoutez une règle pour la classe `auteur`, afin que son texte ait :  
- une taille de 11 pixels,  
- un style italique,    
- un **surlignage jaune** *(background-... à vous de rechercher sur internet !)*.

![ex10](data/ex10.png){: .center width=60%}

---

## 4. Un site de plusieurs pages

Un site web est un **ensemble de pages reliées entre elles** par des liens. Vous allez maintenant relier **deux pages**.

Pour ajouter une page, cliquez sur le bouton **+** de la liste des fichiers de l'éditeur.

![fichier](data/newfile.png){: .center width=40%}

---

### <font color="crimson">Exercice 11 — Une deuxième page (difficile)</font>

✍️ 1. Créez une nouvelle page nommée `reference.html` (page web &rarr; html)

✍️ 2. Dans `index.html`, ajoutez un lien (balise `<a>`) qui permet d'accéder à la page `reference.html`.

✍️ 3. Vérifiez dans l'aperçu que le lien fonctionne.

---

### <font color="crimson">Exercice 12 — Retour à l'accueil (difficile)</font>

✍️ Dans `reference.html`, ajoutez une **image de maison** qui permet de **revenir sur la page `index.html`** lorsqu'on clique dessus.

Testez ensuite l'aller-retour : de `index.html` vers `reference.html`, puis retour vers `index.html`.


**Point technique :** il s'agit du même mécanisme que l'image cliquable de l'exercice 6, mais avec un lien **vers une page de votre propre site** : `href="index.html"` suffit, sans adresse complète, car les deux fichiers sont dans le même dossier.
---

!!! warning "On n'oublie pas d'enregistrer son site !"
    Cliquez sur **Enregistrer** pour **rendre**.
    Je me garde le droit de noter cette activité.
