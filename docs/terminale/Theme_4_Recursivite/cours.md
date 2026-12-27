# Récursivité

![image](data/infini.jpeg){: .center width=60%}

## 1. Première approche
### 1.1. Définition

!!! abstract "Fonction récursive :heart: :heart:"
    Une fonction est dite récursive lorsqu'elle s'appelle elle-même dans ses instructions. 

### 1.2 Un très mauvais exemple
C'est déjà une première chose à comprendre : un programme **peut** être appelé par lui-même, à l'intérieur de sa propre définition.


```python linenums='1'
def bonjour():
    print("Appels infinis, à éviter")
    bonjour()
```

Si on appelle cette fonction, par la commande :

```python
>>> bonjour()
```
La sortie en console sera celle-ci :

```
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
Appels infinis, à éviter
.....
```

Évidemment, ce programme ne s'arrête jamais. Nous sommes obligés de l'arrêter manuellement. Nous sommes tombés dans un piège qui sera systématiquement présent lors d'une programmation récursive. 


### 1.3 La mauvaise réputation

Dans la culture informatique, la récursivité est (trop) souvent abordée par le biais de l'auto-référence, le puits sans fin de la boucle infinie.

On trouve d'ailleurs fréquemment cette définition de la récursivité :

> **Fonction récursive** : fonction qui fait appel à la récursivité. Voir *fonction récursive*.

Google fait la même blague lors d'une recherche sur le terme "récursivité" :

![image](data/google.png){: .center width=60%}

Ou encore ce schéma : 

![comprendre recu](data/copmrendre_recu.png){: .center width=50%}

## 2. Mais alors... Komen sa marche ?

<font size="8">:star: **Le d'un CAS DE BASE** :star:</font>

Le **"cas de base"** sera aussi appelé **"condition d'arrêt"**, c'est une instruction qui permet de stopper l'exécution. Imaginez des escaliers que vous descendez, le sol est la "condition d'arrêt".

*Pour les spé maths'* U~0~ est le cas de base : ![raison](data/raisonnement.png){: .center width=20%}  
Ce qui nous permet de développer notre raisonnement par récurence.


### 2.1 La récursivité en image (BD)


[![image](data/bd.png){: .center width=60%}](data/bd.png){:target="_blank"}


Observez bien la descente puis la remontée de notre vendeur de livre.  
Le cas de base est ici l'étage 0. Il empêche une descente infinie.

Nous coderons bientôt la fonction donnant le prix du livre en fonction de l'étage.

Pour l'instant, intéressons nous à une fonction récursive bien écrite :

### 2.2 Enfin un bon exemple

!!! note "Exemple 1 :heart:"
    ```python linenums='1'
    def mystere(n):
        if n == 0 :
            return 0
        else : 
            return n + mystere(n-1)
    ```

> :writing_hand: Que se passe-t-il lorsqu'on appelle ```mystere(4)``` ?

Trois choses sont essentielles et doivent se retrouver dans tout programme récursif :

- ```lignes 2 et 3``` :  le cas de base (si ```n``` vaut 0 on renvoie *vraiment* une valeur, ici : 0)
- ```ligne 5``` : l'appel récursif
- ```ligne 5``` : la décrémentation du paramètre d'appel, pour atteindre ```n == 0```


**Utilisation de la fonction ```mystere```** 

```python
>>> mystere(0)
0
>>> mystere(4)
10
```

!!! aide "Analyse grâce à PythonTutor"
    <iframe width="800" height="500" frameborder="0" src="https://pythontutor.com/iframe-embed.html#code=def%20mystere%28n%29%3A%0A%20%20%20%20if%20n%20%3D%3D%200%20%3A%0A%20%20%20%20%20%20%20%20return%200%0A%20%20%20%20else%20%3A%20%0A%20%20%20%20%20%20%20%20return%20n%20%2B%20mystere%28n-1%29%0A%0Amystere%284%29&codeDivHeight=400&codeDivWidth=350&cumulative=false&curInstr=0&heapPrimitives=nevernest&origin=opt-frontend.js&py=3&rawInputLstJSON=%5B%5D&textReferences=false"> </iframe>


On voit que l'existence du cas de base pour `n=0` est primordiale pour éviter la récursion infinie.

![](data/diag.png){: .center width=40%}


Cette fonction ```mystere(n)``` calcule donc la somme des entiers positifs inférieurs ou égaux à $n$.


??? info "Remarque historique"
    ```mystere(100)``` est égal à 5050. 
    Une anecdote raconte que [Carl Friedrich Gauss](https://fr.wikipedia.org/wiki/Carl_Friedrich_Gauss) trouva cette valeur de 5050 en quelques secondes, devant son instituteur ébahi.  
    Il venait pour cela d'inventer la formule : 
    $1+2+3+\dots+n=\frac{n(n+1)}{2}$

    Ici, $1+2+3+\dots+100=\frac{100\times 101}{2}=50 \times 101=5050$  
    $101 \times 100$ &rarr; car $1 + 100 + 2 + 99 + 3 + 98 + ... \times 50$


!!! example "Exercice 1"
    :writing_hand: Créez un nouveau dossier dans votre répertoire de travail : ``T4_recursivité``  
    :writing_hand: Créez un nouveau fichier : ``exercices_cours.py``  

    :writing_hand: Codez la fonction ```prix``` de la BD présentée plus haut, qui prend en paramètre un entier positif ```etage``` et qui renvoie le prix de vente de la BD.

    ??? success "Correction"
        ```python linenums='1'
        def prix(etage):
            if etage == 0:
                return 3
            else:
                return 2 * prix(etage - 1)
        ```        



!!! example "Exercice 2"
    On considère la fonction ```factorielle``` (notée $n!$ en mathématiques), qui prend en paramètre un entier positif ```n``` et qui calcule le produit de $n$ et de tous les entiers positifs qui lui sont inférieurs:

    $$ n! = n \times (n-1) \times (n-2) \times  \dots \times 3 \times 2 \times 1$$
    
    Exemple : $5!=5\times4\times3\times2\times1=120$

    Par convention, $1!=1$

    **1.** :writing_hand: Programmez de manière itérative (avec une boucle) la fonction factorielle. On l'appelera ```fact_iter```. 

    ??? question "Code à trou"
        ```python linenums='1'
        def fact_iter(n):
            nb = ...
            for i in range(...):
                nb = ...
            return nb
        ```   

    ??? success "Correction"
        ```python linenums='1'
        def fact_iter(n):
            nb = 1
            for i in range(1, n + 1):
                nb = nb * i
            return nb
        ```         

    **2.** :writing_hand: Programmez maintenant, de façon récursive la fonction factorielle. On l'appelera ```fact_rec```.

    ??? question "Code à trou"
        ```python linenums='1'
        def fact_rec(n):
            if ... : # cas de base
                return ... # lorsqu'on atteint n = 1, on renvoie 1
            else:
                return n * ...
        ```        

    ??? success "Correction :heart: (*à connaître*)"
        ```python linenums='1'
        def fact_rec(n):
            if n == 1:
                return 1
            else:
                return n * fact_rec(n - 1)
        ```   
    Quel paradigme de programmation vous a semblé le plus naturel ?

        

<!--

Lien vers une [correction](https://gist.github.com/glassus/de73e52a753f58e2e29e2ebad5a09871)

-->

## 3. Le mécanisme interne de la récursivité


### 3.1 Notion de pile
Lors d'un appel à une fonction récursive, le processeur utilise une structure de **pile** pour stocker les contextes d'exécution de chaque appel. Dans la notion de pile, seule l'instruction "en tête de la pile" peut être traitée et enlevée (on dit "dépilée").

La pile d'appels de notre fonction ```mystere(5)``` peut donc être schématisée comme ceci :

<center>
<gif-player src="../data/pile_exec.gif" speed="1" play></gif-player>
</center>

<!-- ![](data/pile_exec.webp){: .center width=30%} -->

### 3.2 Limitation de la taille de la pile
Nous venons de voir que notre appel à ```mystere(5)``` générait une pile de hauteur 6 (on parlera plutôt de *profondeur* 6). Cette profondeur est-elle limitée ?


```python
mystere(2962)
```


    ---------------------------------------------------------------------------

    RecursionError                            Traceback (most recent call last)

    <ipython-input-1-386660a434f2> in mystere(n)
          3         return 0
          4     else :
    ----> 5         return n + mystere(n-1)
    

    RecursionError: maximum recursion depth exceeded in comparison


Vous venons de provoquer un "débordement de pile", le célèbre **stack overflow**. 

> De manière générale, les programmes récursifs sont souvent susceptibles de générer un trop grand nombre d'appels à eux-mêmes. Il est > parfois possible de les optimiser, comme nous le verrons dans le cours concernant la **programmation dynamique**.  
> 
> Nous reparlerons aussi de récursivité lorsque nous l'inscrirons dans un paradigme plus global de programmation, qui est **" diviser pour > régner "** (en anglais *divide and conquer*).

## 4. Exemples de récursivité double

### 4.1 La suite de Fibonacci
Considérons la suite numérique ainsi définie :

- $F_0 = 0$
- $F_1 = 1$
- $\forall n \in \mathbb{N}, F_{n+2} = F_{n+1}+F_n$

On a donc $F_2=0+1=1, F_3=F_2+F_1=1+1=2, F_4=F_3+F_2=2+1=3, F_5=F_4+F_3=3+2=5$ ...


!!! example "Exercice 3 "

    :writing_hand: Implémentez de façon récursive la suite de Fibonacci.

    ??? question "Code à trou"
        ```python linenums='1'
        def fibo(n):
            if ... : # il y a deux cas de base
                return 0   
            elif n == 1 :
                return ...
            else :
                return ... # la suite
        ```

    ??? success "Correction :heart: (*à connaître*)"
        ```python linenums='1'
        def fibo(n):
            if n == 0 :
                return 0   
            elif n == 1 :
                return 1
            else :
                return fibo(n-1) + fibo(n-2)
        ```
      
        
**Observation de la pile d'exécution**

Appelons ```F(n)``` la fonction calculant de manière récursive le n-ième terme de la suite. Observons en détail la pile d'exécution lors du calcul de ```F(4)```.


<center>
<gif-player src="../data/pile_fibo.gif" speed="1" play></gif-player>
</center>


!!! aide "Analyse grâce à PythonTutor"
    <iframe width="800" height="500" frameborder="0" src="https://pythontutor.com/iframe-embed.html#code=def%20fibo%28n%29%3A%0A%20%20%20%20%0A%20%20%20%20if%20n%20%3D%3D%200%20or%20n%20%3D%3D%201%20%3A%0A%20%20%20%20%20%20%20%20return%20n%0A%20%20%20%20else%20%3A%0A%20%20%20%20%20%20%20%20return%20fibo%28n-1%29%20%2B%20fibo%28n-2%29%0A%0Aprint%28fibo%284%29%29&codeDivHeight=400&codeDivWidth=350&cumulative=false&curInstr=0&heapPrimitives=nevernest&origin=opt-frontend.js&py=3&rawInputLstJSON=%5B%5D&textReferences=false"> </iframe>

On s'aperçoit notamment que :

- les appels récursifs ne sont **PAS** simultanés. On pourrait s'imaginer que la relation $F_4=F_3+F_2$ allait déclencher deux "appels" récursifs calculant respectivement $F_3$ et $F_2$. Il n'en est rien, on va jusqu'au bout du calcul de $F_3$ avant de s'intéresser à $F_2$.  
  
- conséquence de la remarque précédente : le calcul de $F_2$ s'effectue 2 fois. Une amélioration future (appelée **mémoïsation**, voir le cours de programmation dynamique) sera de conserver cette valeur de $F_2$ afin d'améliorer les calculs.


Le module ```rcviz``` permet d'observer l'arbre des appels récursifs.   

Voici un exemple avec l'arbre d'appel de ```fibo(6)``` :

![image](data/arbre.png){: .center width=100%}

On y remarque (par exemple) que ```fibo(2)``` est calculé 5 fois. 


### 4.2 Comparaison des performances

??? warning "Partie hors programme, dictionnaire et compléxité à voir avant"
    !!! example "Exercice 4"

        Écrire une fonction ```fibo_imperatif(n)``` qui calcule de façon directe (*impérative*) le n-ième terme de la suite de Fibonacci. On pourra par exemple utiliser un dictionnaire.


        ??? success "Correction"
            ```python linenums='1'
            def fibo_imperatif(n):
                f = {}
                f[0] = 0
                f[1] = 1
                for k in range(2, n+1):
                    f[k] = f[k-1] + f[k-2]
                return f[n]
            ```        



    Construisons une fonction ```comparaison``` qui affichera le temps de calcul pour chacune des deux fonctions ```fibo_imperatif``` et ```fibo_recursif``` :

    ```python linenums='1'
    import time

    def fibo_imperatif(n):
        ...

    def fibo_recursif(n):
        if n == 0 :
            return 0   
        elif n == 1 :
            return 1
        else :
            return fibo_recursif(n-1) + fibo_recursif(n-2)


    def comparaison(n):
        t0 = time.time()
        fibo_imperatif(n)
        print("algo impératif : ", time.time() - t0)
        t0 = time.time()
        fibo_recursif(n)
        print("algo récursif : ", time.time() - t0)



    ```

    ```python linenums='1'
    import time

    def fibo_imperatif(n):
        f = {}
        f[0] = 0
        f[1] = 1
        for k in range(2, n+1):
            f[k] = f[k-1] + f[k-2]
        return f[n]

    def fibo_recursif(n):
        if n == 0 :
            return 0   
        elif n == 1 :
            return 1
        else :
            return fibo_recursif(n-1) + fibo_recursif(n-2)


    def comparaison(n):
        t0 = time.time()
        fibo_imperatif(n)
        print("algo impératif : ", time.time() - t0)
        t0 = time.time()
        fibo_recursif(n)
        print("algo récursif : ", time.time() - t0)


    ```



    :arrow_right: **Résultats**

    ```python
    >>> comparaison(10)
    algo impératif :  6.9141387939453125e-06
    algo récursif :  1.7642974853515625e-05
    >>> comparaison(20)
    algo impératif :  7.62939453125e-06
    algo récursif :  0.0021445751190185547
    >>> comparaison(30)
    algo impératif :  1.8596649169921875e-05
    algo récursif :  0.25478553771972656
    >>> comparaison(40)
    algo impératif :  1.1920928955078125e-05
    algo récursif :  31.332343339920044
    ```


    La fonction récursive apparait donc **beaucoup**, beaucoup plus lente que l'impérative (ici d'un facteur 100 pour toute augmentation de 10 du paramètre ```n```.)

    :warning: **Attention :** cette comparaison des vitesses d'éxécution peut être critiquée car les deux programmes n'ont pas la même _complexité_. Nous étudierons la complexité au moment des algorithmes de tri. La complexité des fonctions récursives n'est pas au programme de NSI.


    Peut-on résumer la récursivité à une méthode élégante mais inefficace ? Ce serait réducteur : l'efficacité c'est _aussi_ avoir un code lisible et intuitif. Nous en reparlerons lors du parcours des arbres et des graphes. (cf aussi l'exercice sur les Tours de Hanoï)

## 5. Annexe : dessins récursifs grâce au module ```turtle``` 
Le module ```turtle``` permet de faire des tracés basiques. Mais dès l'instant où on met de la récursivité dans le code, les résultats peuvent devenir très surprenants, et aboutir à des structures [fractales](https://fr.wikipedia.org/wiki/Fractale){. target="_blank"}.

```python linenums='1'
from turtle import *

ang = 40

def trace(n,l):
    if n == 0 :
        return None
    else :
        forward(l)
        left(ang)
        trace(n-1, 0.7*l)
        right(2*ang)
        trace(n-1, 0.7*l)
        left(ang)
        forward(-l)

        
penup()        
goto(0,-80)
pendown()
left(90)
speed(0)

trace(5,100)
```


<center>
<gif-player src="../data/arbre.gif" speed="1" play></gif-player>
</center>


??? info "Astuce pour dessin instantanné dans Turtle"
    ```python
    wn = Screen()
    wn.tracer(0)

    # code

    wn.update()
    ```


