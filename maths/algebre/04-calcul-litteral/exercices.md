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
