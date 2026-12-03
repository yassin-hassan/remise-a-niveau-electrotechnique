# Calcul littéral (cours 4e)

**Source :** Yvan Monka, cours de 4e sur le calcul littéral
**Date :** 2026-12-02

### Exercice 1 : aire d'une figure en fonction de x

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-02
**Brouillon :** [scan](brouillons/2026-12-02-aire-figure.pdf)

#### Énoncé

La figure est un rectangle dont on a retiré un coin en forme de carré, en bas à gauche. Les trois segments marqués d'un trait mesurent $x$. Le côté du bas mesure $6$.

1. Exprimer, en fonction de $x$, l'aire de la figure.
2. Calculer son aire lorsque $x = 3$ et $x = 4$.

#### Résolution

1. Aire de la figure :

$$x^2 + 6 \times 2x$$

$$= x^2 + 12x$$

$$= x(x + 12)$$

2. Pour $x = 3$ :

$$3(3 + 12) = 9 + 36 = 45$$

Pour $x = 4$ :

$$4(4 + 12) = 16 + 48 = 64$$

#### Résultat

1. L'aire de la figure est $x^2 + 12x = x(x + 12)$.
2. Pour $x = 3$, l'aire vaut $45$. Pour $x = 4$, l'aire vaut $64$.

### Exercice 2 : aire d'un rectangle privé de quatre carrés

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-02
**Brouillon :** [question 1](brouillons/2026-12-02-aire-rectangle-quatre-carres.pdf), [question 2](brouillons/2026-12-02-aire-rectangle-quatre-carres-graphique.pdf), [correction](brouillons/2026-12-02-aire-rectangle-quatre-carres-graphique-correction.pdf)

#### Énoncé

On enlève quatre carrés superposables aux quatre coins d'un rectangle de 20 cm de longueur et 13 cm de largeur. On s'intéresse à l'aire de la figure restante (en blanc).

1. En prenant comme variable le côté d'un carré, exprime l'aire de la figure restante.
2. Construire la représentation graphique de l'aire de la partie restante en fonction de la longueur du côté des carrés.

#### Résolution

1. Aire du rectangle :

$$A = 20 \times 13 = 260$$

Côté d'un carré $= x$, donc aire d'un carré $= x^2$. On en a 4 :

$$4 \times x^2 = 4x^2$$

Aire de la figure restante :

$$260 - 4x^2 = 2(130 - 2x^2)$$

2. Repère commencé : axe horizontal gradué 0, 1, 3, 6, 7 ; axe vertical gradué jusqu'à 260. Aucun point placé.

$$A(x) = 260 - 4x^2$$

$$A(6{,}5) = 260 - 4 \times (6{,}5)^2$$

$$= 260 - 4 \times \left(6\tfrac{1}{2}\right)^2$$

$$= 260 - 4 \times \left(6 + \frac{1}{2}\right)^2$$

$$= 260 - 4 \times 6^2 + 2 \times 6 \times \frac{1}{2} + \left(\frac{1}{2}\right)^2$$

$$= 260 - 4 \times 6^2 + 6 + \left(\frac{1}{2}\right)^2$$

$$= 260 - 4 \times 36 + + \frac{1}{4}$$

$$= 260 - 144 + \frac{1}{4}$$

$$= 116 + \frac{1}{4} = 116{,}25$$

Graphique non tracé : exercice arrêté après le calcul de $A(6{,}5)$, le principe étant compris.

#### Résultat

1. L'aire de la figure restante est $260 - 4x^2 = 2(130 - 2x^2)$.
2. $A(6{,}5) = 91$ (après correction, voir ci-dessous). Graphique non tracé.

#### Erreur et correction

Question 2, calcul de $A(6{,}5)$ :

- **Erreur 1 :** ligne $= 260 - 4 \times 6^2 + 2 \times 6 \times \frac{1}{2} + \left(\frac{1}{2}\right)^2$. Parenthèses oubliées après le développement de $\left(6 + \frac{1}{2}\right)^2$ : le facteur $-4$ ne s'applique plus qu'à $6^2$ au lieu de s'appliquer aux trois termes.
- **Erreur 2 :** ligne $= 260 - 4 \times 36 + + \frac{1}{4}$. Le terme $+6$ de la ligne précédente a disparu.
- **Correction :** je reprends le développement de $(a+b)^2$ :

$$(a+b)^2 = (a+b) \times (a+b)$$

$$= a(a+b) + b(a+b)$$

$$= a^2 + ab + ba + b^2$$

$$= a^2 + 2ab + b^2$$

Puis le calcul, en gardant les parenthèses :

$$A(x) = 260 - 4x^2$$

$$A(6{,}5) = 260 - 4(6{,}5)^2$$

$$= 260 - 4\left(6 + \frac{1}{2}\right)^2$$

$$= 260 - 4\left(6^2 + \left(2 \times 6 \times \frac{1}{2}\right) + \left(\frac{1}{2}\right)^2\right)$$

$$= 260 - 4\left(36 + 6 + \frac{1}{4}\right)$$

$$= 260 - 4\left(42 + \frac{1}{4}\right)$$

$$= 260 - 4 \times 42 - 4 \times \frac{1}{4}$$

$$= 260 - 168 - 1$$

$$= 260 - 169$$

$$= 91$$

- **À retenir :** quand un facteur multiplie un carré à développer, garder le développement entre parenthèses jusqu'à la distribution du facteur. Relire chaque ligne pour vérifier qu'aucun terme ne disparaît.

### Exercice 3 : calcul mental avec la distributivité

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-02
**Brouillon :** [scan](brouillons/2026-12-02-calcul-mental-distributivite.pdf)

#### Énoncé

Calculer.

1. $87 \times 101$
2. $43 \times 999$
3. $28 \times 105$

#### Résolution

1.

$$87 \times 101 = 87(100 + 1)$$

$$= 87 \times 100 + 87 \times 1$$

$$= 8700 + 87$$

$$= 8787$$

2.

$$43 \times 999 = 43(1000 - 1) = 43 \times 1000 - 43 \times 1$$

$$= 43\,000 - 43$$

$$= 42\,957$$

3.

$$28 \times 105 = 28(100 + 5) = 28 \times 100 + 28 \times 5$$

$$= 2800 + 140 = 2940$$

#### Résultat

1. $87 \times 101 = 8787$
2. $43 \times 999 = 42\,957$
3. $28 \times 105 = 2940$

### Exercice 4 : calcul mental avec la distributivité (suite)

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-02
**Brouillon :** [scan](brouillons/2026-12-02-calcul-mental-distributivite-2.pdf)

#### Énoncé

Calculer.

a) $43 \times 101$

b) $37 \times 99$

c) $46 \times 1005$

#### Résolution

a)

$$43 \times 101 = 43(100 + 1) = 43 \times 100 + 43$$

$$= 4300 + 43 = 4343$$

b)

$$37 \times 99 = 37(100 - 1) = 37 \times 100 - 37$$

$$= 3700 - 37 = 3663$$

c)

$$46 \times 1005 = 46(1000 + 5)$$

$$= 46 \times 1000 + 46 \times 5 = 46\,000 + 230$$

$$= 46\,230$$

#### Résultat

a) $43 \times 101 = 4343$

b) $37 \times 99 = 3663$

c) $46 \times 1005 = 46\,230$

### Exercice 5 : développer

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-02
**Brouillon :** [scan](brouillons/2026-12-02-developper.pdf)

#### Énoncé

Développer.

a) $2(x - 3)$

b) $-3(x - 4)$

c) $-(2 - x)$

d) $2x(1 - 3x)$

#### Résolution

a) $2(x - 3) = 2x - 6$

b) $-3(x - 4) = -3x + 12$

c) $-(2 - x) = x - 2$

d) $2x(1 - 3x) = 2x - 6x^2$

#### Résultat

a) $2x - 6$

b) $-3x + 12$

c) $x - 2$

d) $2x - 6x^2$

### Exercice 6 : factoriser

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-02
**Brouillon :** [scan](brouillons/2026-12-02-factoriser.pdf)

#### Énoncé

Factoriser les expressions :

a) $3x + 3y$

b) $2x - 5x$

c) $4x + 8y$

d) $15a - 5b$

#### Résolution

a) $3x + 3y = 3(x + y)$

b) $2x - 5x = x(2 - 5) = -3x$

c) $4x + 8y = 4(x + 2y)$

d) $15a - 5b = 5(3a - b)$

#### Résultat

a) $3(x + y)$

b) $x(2 - 5) = -3x$

c) $4(x + 2y)$

d) $5(3a - b)$

### Exercice 7 : réduire

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-reduire.pdf)

#### Énoncé

Réduire.

a) $4x + 3x$

b) $2a + 4 - 3a + 6 - 2a + 8a - 8$

c) $x^2 + 8x - 7 - 8x + 14 - 2x^2 + 3x$

#### Résolution

a) $4x + 3x = x(4 + 3) = 7x$

b) Les termes $2a$ et $-2a$ sont barrés (ils s'annulent).

$$2a + 4 - 3a + 6 - 2a + 8a - 8$$

$$= 2 + 5a$$

c) Les termes $8x$ et $-8x$ sont barrés (ils s'annulent).

$$x^2 + 8x - 7 - 8x + 14 - 2x^2 + 3x$$

$$= -x^2 + 3x + 7$$

#### Résultat

a) $7x$

b) $2 + 5a$

c) $-x^2 + 3x + 7$

### Exercice 8 : réduire (suite)

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-reduire-2.pdf), [correction](brouillons/2026-12-03-developper-reduire.pdf)

#### Énoncé

Réduire.

a) $x + 2 - 3x - 5$

b) $3a + 8 + 9 - a + 6a + 2$

c) $-3y + 5 - 2y + 5$

#### Résolution

a)

$$x + 2 - 3x - 5$$

$$= -2x - 3$$

b)

$$3a + 8 + 9 - a + 6a + 2$$

$$= 8a + 19 = 8(a + 2)$$

c)

$$-3y + 5 - 2y + 5$$

$$= -5y + 10 = 5(2 - y)$$

#### Résultat

a) $-2x - 3$

b) $8a + 19$ (après correction, voir ci-dessous)

c) $-5y + 10 = 5(2 - y)$

#### Erreur et correction

Question b) :

- **Erreur :** ligne $= 8a + 19 = 8(a + 2)$. La factorisation est fausse : $8(a + 2)$ ne redonne pas $8a + 19$.
- **Correction :** j'ai barré la factorisation et gardé l'expression réduite :

$$3a + 8 + 9 - a + 6a + 2 = 8a + 19$$

- **À retenir :** une factorisation se vérifie en redéveloppant. Si on ne retrouve pas l'expression de départ, elle est fausse.

### Exercice 9 : développer et réduire

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-developper-reduire.pdf)

#### Énoncé

Développer et réduire.

a) $3(x - 5) + 2x$

b) $-4(2 - x) + 3(x - 4)$

#### Résolution

a)

$$3(x - 5) + 2x$$

$$= 3x - 15 + 2x$$

$$= 5x - 15$$

b)

$$-4(2 - x) + 3(x - 4)$$

$$= -8 + 4x + 3x - 12$$

$$= 7x - 20$$

#### Résultat

a) $5x - 15$

b) $7x - 20$

### Exercice 10 : développer et réduire (suite)

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-developper-reduire-2.pdf)

#### Énoncé

Développer et réduire.

a) $2(x - 3) + 4(1 - x)$

b) $-3(1 - 2x) - 2(x + 5)$

#### Résolution

a)

$$2(x - 3) + 4(1 - x)$$

$$= 2x - 6 + 4 - 4x$$

$$= -2x - 2 = -2(x + 1)$$

b)

$$-3(1 - 2x) - 2(x + 5)$$

$$= -3 + 6x - 2x - 10$$

$$= 4x - 13$$

#### Résultat

a) $-2x - 2 = -2(x + 1)$

b) $4x - 13$

### Exercice 11 : prouver une égalité

**Source :** Yvan Monka, calcul littéral
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-prouver-egalite.pdf)

#### Énoncé

Prouver, pour tout $x$, l'égalité :

$$5(x - 3) + 10 = -12 + 7(x + 1) - 2x$$

#### Résolution

Membre de gauche :

$$5(x - 3) + 10 = 5x - 15 + 10 = 5x - 5 = 5(x - 1)$$

Membre de droite :

$$-12 + 7(x + 1) - 2x = -12 + 7x + 7 - 2x$$

$$= 5x - 5 = 5(x - 1)$$

#### Résultat

Les deux membres valent $5x - 5 = 5(x - 1)$.

### Exercice 12 : réduire (avec des carrés)

**Source :** Yvan Monka, calcul littéral, activités et problèmes, puzzle (expressions à réduire choisies pour retomber sur des cases de la grille réponse)
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-reduire-3.pdf)

#### Énoncé

Réduire.

a) $3x^2 + 7x - 8 + 2x^2 + 4x + 5$

b) $4x^2 - 3x + 9 - 6x^2 + 8x + 4$

c) $2x^2 - (3x^2 + 5x - 4) + 2x + 3$

#### Résolution

a)

$$3x^2 + 7x - 8 + 2x^2 + 4x + 5$$

$$= 5x^2 + 11x - 3$$

b)

$$4x^2 - 3x + 9 - 6x^2 + 8x + 4$$

$$= -2x^2 + 5x + 13$$

c)

$$2x^2 - (3x^2 + 5x - 4) + 2x + 3$$

$$= 2x^2 - 3x^2 - 5x + 4 + 2x + 3$$

$$= -x^2 - 3x + 7$$

#### Résultat

a) $5x^2 + 11x - 3$

b) $-2x^2 + 5x + 13$

c) $-x^2 - 3x + 7$

### Exercice 13 : simplifier et réduire

**Source :** Yvan Monka, calcul littéral, activités et problèmes, simplifier et réduire, exercice 1 (expressions I, P et U)
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-simplifier-reduire.pdf), [correction](brouillons/2026-12-03-simplifier-reduire-correction.pdf)

#### Énoncé

Simplifier et réduire les expressions.

$I = x \times 2x + 3 + 5x^2 - 6x$

$P = (3x - 5x^2) - (12x - 7)$

$U = 1 - (2 - 3x) - (-2x - 7)$

#### Résolution

$I$ :

$$x + 2x + 3 + 5x^2 - 6x$$

$$= 5x^2 - 3x + 3$$

$P$ :

$$3x - 5x^2 - (12x - 7)$$

$$= 3x - 5x^2 - 12x + 7$$

$$= -5x^2 - 9x + 7$$

$U$ :

$$1 - (2 - 3x) - (-2x - 7)$$

$$1 - 2 + 3x + 2x + 7$$

$$= 5x + 6$$

#### Résultat

$I = 7x^2 - 6x + 3$ (après correction, voir ci-dessous)

$P = -5x^2 - 9x + 7$

$U = 5x + 6$

#### Erreur et correction

Expression $I$ :

- **Erreur :** première ligne $x + 2x + 3 + 5x^2 - 6x$. Le produit $x \times 2x$ de l'énoncé a été recopié comme une somme $x + 2x$.
- **Correction :** j'ai rétabli le signe $\times$, barré le résultat faux, puis calculé le produit avant de regrouper :

$$x \times 2x + 3 + 5x^2 - 6x = 2x^2 + 3 + 5x^2 - 6x$$

$$= 7x^2 - 6x + 3$$

- **À retenir :** recopier l'énoncé en vérifiant chaque signe d'opération. $x \times 2x$ donne un terme en $x^2$, pas en $x$.

### Exercice 14 : réduire (puzzle)

**Source :** Yvan Monka, calcul littéral, activités et problèmes, puzzle (face A)
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-puzzle-reduire.pdf)

#### Énoncé

Réduire les expressions.

a) $(-2x)^2 - (-2x) - (+2)$

b) $(3x)^2 - (2 \times 4x + 5)$

c) $-5 \times (9x^2) + 4 \times 3x - (-2)$

#### Résolution

a)

$$(-2x)^2 - (-2x) - (+2)$$

$$= 4x^2 + 2x - 2 = 2(2x^2 + x - 1)$$

b)

$$(3x)^2 - (2 \times 4x + 5)$$

$$= 9x^2 - (8x + 5)$$

$$= 9x^2 - 8x - 5$$

c)

$$-5 \times (9x^2) + 4 \times 3x - (-2)$$

$$= -45x^2 + 12x + 2$$

#### Résultat

a) $4x^2 + 2x - 2 = 2(2x^2 + x - 1)$

b) $9x^2 - 8x - 5$

c) $-45x^2 + 12x + 2$

### Exercice 15 : développer et réduire (puzzle)

**Source :** Yvan Monka, calcul littéral, activités et problèmes, puzzle développer et réduire (face B)
**Date :** 2026-12-03
**Brouillon :** [scan](brouillons/2026-12-03-puzzle-developper-reduire.pdf)

#### Énoncé

Développer et réduire les expressions.

a) $-3x(-2x + 6) - x(4x - 2)$

b) $-3x(4x - 8) + 5x(-7 + 2x)$

c) $7x(3x - 2) - 2x(-6 + x)$

#### Résolution

a)

$$-3x(-2x + 6) - x(4x - 2)$$

$$= 6x^2 - 18x - 4x^2 + 2x$$

$$= 2x^2 - 16x = 2(x^2 - 8x)$$

b)

$$-3x(4x - 8) + 5x(-7 + 2x)$$

$$= -12x^2 + 24x - 35x + 10x^2$$

$$= -2x^2 - 11x$$

c)

$$7x(3x - 2) - 2x(-6 + x)$$

$$= 21x^2 - 14x + 12x - 2x^2$$

$$= 19x^2 - 2x$$

#### Résultat

a) $2x^2 - 16x = 2(x^2 - 8x)$

b) $-2x^2 - 11x$

c) $19x^2 - 2x$
