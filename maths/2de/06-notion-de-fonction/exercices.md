# Notion de fonction (cours 2de)

**Source :** Yvan Monka, cours de 2de sur la notion de fonction
**Date :** 2026-12-30

### Exercice 1 : images, antécédents et point d'une courbe

**Source :** Yvan Monka, notion de fonction
**Date :** 2026-12-31
**Brouillon :** [photo](brouillons/2026-12-31-fonction-images-antecedents.pdf)

#### Énoncé

(Énoncé reconstitué depuis le brouillon.)

Soit la fonction $f$ définie par $f(x) = x^2 + 3$, de courbe $C$.

1. Compléter :
   - a) $f : 5 \mapsto \ldots$
   - b) $f : \ldots \mapsto 12$
   - c) $f(-1) = \ldots$
   - d) $f(\ldots) = 3$
2. Le point $A(-2 \, ; 7)$ appartient-il à la courbe $C$ ?

#### Résolution

**1. a)**

$$f : 5 \mapsto 5^2 + 3 = 25 + 3 = 28$$

**1. b)**

$$x^2 + 3 = 12$$

$$x^2 = 12 - 3 = 9$$

$$x = \sqrt{9} = 3$$

$$f : 3 \mapsto 12$$

**1. c)**

$$f(-1) = (-1)^2 + 3 = 1 + 3 = 4$$

**1. d)**

$$x^2 + 3 = 3$$

$$x^2 = 3 - 3$$

$$x^2 = 0$$

$$x = 0$$

$$f(0) = 3$$

**2.**

$$(-2)^2 + 3 = 4 + 3 = 7$$

$$A(-2 \, ; 7) \in C$$

#### Résultat

$f(5) = 28$ ; antécédents de 12 : $3$ et $-3$ après correction ; $f(-1) = 4$ ; antécédent de 3 : $0$ ; $A \in C$.

#### Erreur et correction

- **Erreur :** question 1. b), solution oubliée en passant de $x^2 = 9$ à $x = \sqrt{9}$.
- **Correction :** $x = 3$ ou $x = -3$. À la question 1. d), une seule solution, car $-0 = 0$.
- **À retenir :** $x^2 = a$ a deux solutions, $\sqrt{a}$ et $-\sqrt{a}$, quand $a$ est positif.

### Exercice 2 : équation avec un carré

**Source :** Yvan Monka, notion de fonction
**Date :** 2026-12-31
**Brouillon :** [photo](brouillons/2026-12-31-fonction-vrai-faux.pdf), haut de la page

#### Énoncé

(Énoncé reconstitué depuis le brouillon.)

Résoudre $x^2 + 1 = 10$.

#### Résolution

$$x^2 + 1 = 10$$

$$x^2 = 9$$

$$x = -\sqrt{9} = -3 \quad \text{ou} \quad x = \sqrt{9} = 3$$

#### Résultat

$x = -3$ ou $x = 3$.

### Exercice 3 : vrai ou faux sur les images et les antécédents

**Source :** Yvan Monka, notion de fonction
**Date :** 2026-12-31
**Brouillon :** [photo](brouillons/2026-12-31-fonction-vrai-faux.pdf)

#### Énoncé

On considère la fonction $f$ définie sur $[-1 \, ; +\infty[$ par $f(x) = 3 - \sqrt{x + 1}$. Vrai ou faux ?

1. L'image de 8 est 0.
2. Un antécédent de 0 est 2.
3. $-1 \mapsto 3$
4. $f(15) = -1$
5. Tableau de valeurs :

| $x$ | 3 | 4 |
|---|---|---|
| $f(x)$ | 1 | 2 |

#### Résolution

**1.**

$$f(8) = 3 - \sqrt{8 + 1} = 3 - \sqrt{9} = 3 - 3 = 0 \quad \text{vrai}$$

**2.**

$$f(2) = 3 - \sqrt{2 + 1} = 3 - \sqrt{3} \quad \text{faux}$$

**3.**

$$f(-1) = 3 - \sqrt{-1 + 1} = 3 - \sqrt{0} = 3 \quad \text{vrai}$$

**4.**

$$f(15) = 3 - \sqrt{15 + 1} = 3 - \sqrt{16} = 3 - 4 = -1 \quad \text{vrai}$$

**5.**

$$f(3) = 3 - \sqrt{3 + 1} = 3 - \sqrt{4} = 3 - 2 = 1 \quad \text{vrai}$$

$$f(4) = 3 - \sqrt{4 + 1} = 3 - \sqrt{5} \quad \text{faux}$$

#### Résultat

1. Vrai ; 2. Faux ; 3. Vrai ; 4. Vrai ; 5. Faux, à cause de $f(4)$.

### Exercice 4 : antécédents par lecture graphique et par le calcul

**Source :** Yvan Monka, notion de fonction
**Date :** 2027-01-01
**Brouillon :** [photo](brouillons/2027-01-01-fonction-antecedents-graphique-calcul.pdf)

#### Énoncé

On considère la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = x^2 - x - 6$. Sa courbe est donnée.

1. - a) Déterminer graphiquement les antécédents de 0.
   - b) Prouver que $f(x) = (x + 2)(x - 3)$.
   - c) Retrouver par calcul le résultat de la question 1. a).
2. - a) Déterminer graphiquement les antécédents de $-4$.
   - b) Démontrer que $x^2 - x - 2 = (x + 1)(x - 2)$.
   - c) Retrouver par calcul le résultat de la question 2. a).

#### Résolution

**1. a)** $x = 3$ ; $x = -2$

**1. b)**

$$(x + 2)(x - 3) = x^2 - 3x + 2x - 6 = x^2 - x - 6$$

**1. c)**

$$f(3) = 3^2 - 3 - 6 = 9 - 3 - 6 = 0$$

$$f(-2) = (-2)^2 + 2 - 6 = 4 + 2 - 6 = 0$$

**2. a)** $x = -1$ ; $x = 2$

**2. b)**

$$(x + 1)(x - 2) = x^2 - 2x + x - 2 = x^2 - x - 2$$

**2. c)**

$$f(-1) = (-1)^2 - (-1) - 6 = 1 + 1 - 6 = -4$$

$$f(2) = 2^2 - 2 - 6 = 4 - 8 = -4$$

#### Résultat

Antécédents de 0 : $-2$ et $3$. Antécédents de $-4$ : $-1$ et $2$.

#### Erreur et correction

- **Erreur :** questions 1. c) et 2. c), méthode. J'ai calculé les images des valeurs lues sur le graphique au lieu de résoudre l'équation : cela ne prouve pas que ce sont les seuls antécédents.
- **Correction** ([photo](brouillons/2027-01-01-fonction-antecedents-correction.pdf)) :

$$f(x) = 0$$

$$(x + 2)(x - 3) = 0$$

$$x = -2 \qquad x = 3$$

et

$$f(x) = -4$$

$$x^2 - x - 6 + 4 = 0$$

$$x^2 - x - 2 = 0$$

$$(x + 1)(x - 2) = 0$$

$$x = -1 \qquad x = 2$$

- **À retenir :** « par calcul » veut dire résoudre $f(x) = k$ : tout passer d'un côté, factoriser, produit nul. Calculer l'image sert ensuite de vérification.

### Exercice 5 : images avec un quotient, antécédents avec un carré

**Source :** manuel Odyssée 2de (Hatier), repris par Yvan Monka, notion de fonction
**Date :** 2027-01-01
**Brouillon :** [photo, question 1](brouillons/2027-01-01-fonction-images-quotient.pdf), [photo, question 2](brouillons/2027-01-01-fonction-antecedents-carre.pdf)

#### Énoncé

1. Soit $f$ la fonction donnée par $f(x) = 1 + \frac{-5}{x + 2}$.
   - a) Calculer les images par $f$ des nombres réels 2, 3 et 4.
   - b) Peut-on calculer l'image de $-2$ par $f$ ?
2. Soit $f$ la fonction définie sur $\mathbb{R}$ par $f(x) = x^2 - 3$.
   - a) Déterminer un antécédent de 6 par $f$.
   - b) Déterminer un antécédent de $-3$ par $f$.

#### Résolution

**1. a)**

$$f(2) = 1 + \frac{-5}{4} = \frac{4 - 5}{4} = \frac{-1}{4}$$

$$f(3) = 1 + \frac{-5}{3 + 2} = 1 - 1 = 0$$

$$f(4) = 1 + \frac{-5}{6} = \frac{6 - 5}{6} = \frac{1}{6}$$

**1. b)** Non, $f$ n'est pas définie quand $x = -2$.

**2. a)**

$$f(x) = 6$$

$$x^2 - 3 = 6$$

$$x^2 = 9$$

$$x = -\sqrt{9} = -3 \quad \text{ou} \quad x = \sqrt{9} = 3$$

**2. b)**

$$f(x) = -3$$

$$x^2 - 3 = -3$$

$$x^2 = 0$$

$$x = 0$$

#### Résultat

1. $f(2) = -\frac{1}{4}$ ; $f(3) = 0$ ; $f(4) = \frac{1}{6}$ ; pas d'image pour $-2$.
2. Antécédents de 6 : $-3$ et $3$. Antécédent de $-3$ : $0$.

### Exercice 6 : équations et inéquation résolues graphiquement

**Source :** manuel Odyssée 2de (Hatier), repris par Yvan Monka, notion de fonction
**Date :** 2027-01-01
**Brouillon :** [photo](brouillons/2027-01-01-fonction-resolution-graphique.pdf)

#### Énoncé

La représentation graphique d'une fonction $f$ définie sur $[-5 \, ; 8]$ est donnée. Résoudre graphiquement sur cet intervalle :

- a) $f(x) = 2$
- b) $f(x) = -3$
- c) $f(x) \leq -3$

#### Résolution

**a)** $f(1) = 2$ ; $f(2) = 2$ ; $f(6) = 2$

**b)** $f(-4) = -3$ ; $f(-1) = -3$ ; $f(3) = -3$ ; $f(4) = -3$

**c)** $S = [-4 \, ; -1] \cup [3 \, ; 4]$

#### Résultat

a) $1$, $2$ et $6$ ; b) $-4$, $-1$, $3$ et $4$ ; c) $S = [-4 \, ; -1] \cup [3 \, ; 4]$.

### Exercice 7 : QCM sur les fonctions

**Source :** Yvan Monka, fonctions, QCM en vidéo
**Date :** 2027-01-02

#### Énoncé

Cinq questions à choix multiples (propositions écartées non recopiées) :

1. Une parabole est tracée. Lire l'image de $2$.
2. Même courbe. Lire des antécédents de $2$.
3. La courbe est celle de $f(x) = x^2 - 6x + 7$. Donner l'ensemble des solutions de $x^2 - 6x + 7 < -1$.
4. Une courbe est tracée sur $[-3 \, ; 1]$. Choisir son tableau de variations.
5. Un tableau de variations est donné sur $[-5 \, ; 10]$ : $f(-5) = -1$, $f(1) = -3$, $f(3) = 2$, $f(10) = -5$. Choisir l'affirmation vraie.

#### Résolution

Cinq réponses justes sur cinq. Seule trace écrite : le tableau de variations de la question 4, en haut du [brouillon de l'exercice 15 d'électricité](../../../electricite/01-notions-de-base/brouillons/2027-01-02-branches-qui-se-rejoignent.pdf).

#### Résultat

1. B : $-1$.
2. C : $1$ et $5$.
3. B : $]2 \, ; 4[$.
4. C : $f$ croissante de $-1$ à $3$ sur $[-3 \, ; -2]$, décroissante de $3$ à $-1$ sur $[-2 \, ; 0]$, croissante de $-1$ à $3$ sur $[0 \, ; 1]$.
5. A : $-4$ possède un antécédent.
