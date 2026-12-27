# Notions de base de l'électricité

**Source :** notes personnelles, puis cours d'électricité de Fabrice Sincère, chapitre 1
**Date :** 2026-12-17

Notes de cours :
- [Notions de base](notes-de-cours/notions-de-base.md)
- [Circuit électrique, intensité, tension](notes-de-cours/circuit-intensite-tension.md)
- [Grandeurs et unités électriques](notes-de-cours/grandeurs-et-unites.md)

### Exercice 1 : intensité à partir d'un débit d'électrons

**Source :** Fabrice Sincère, chapitre 1, application numérique
**Date :** 2026-12-26
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Dans un fil, le débit est de 100 milliards d'électrons par seconde. Calculer l'intensité correspondante.

#### Résolution

$$Q = 100 \times 10^{9} \times 1{,}6 \times 10^{-19} = 1{,}6 \times 10^{-8} \text{ C}$$

Cette charge passe en 1 seconde :

$$I = 1{,}6 \times 10^{-8} \text{ A}$$

$$I = 1{,}6 \times 10^{-2} \ \mu\text{A} = 16 \text{ nA}$$

#### Résultat

$I = 16$ nA.

#### Erreur et correction

- **Erreur :** conversion de l'intensité. $1{,}6 \times 10^{-5}$ µA au premier essai, puis $1{,}6$ nA au lieu de $16$ nA.
- **Correction :** $1{,}6 \times 10^{-2}$ µA, puis $1{,}6 \times 10$ nA, soit $16$ nA.
- **À retenir :** milli $10^{-3}$, micro $10^{-6}$, nano $10^{-9}$.

### Exercice 2 : loi des nœuds, trois flèches entrantes

**Source :** Fabrice Sincère, chapitre 1, application numérique (variante ajoutée pour l'entraînement)
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Trois courants $i_1$, $i_2$ et $i_3$ ont leur flèche dirigée vers un même nœud. $i_1 = +1$ A et $i_2 = +2$ A. Calculer $i_3$.

Variante : mêmes flèches, $i_1 = -1$ A et $i_2 = +2$ A.

#### Résolution

$$i_1 + i_2 = -i_3$$

$$i_3 = -3 \text{ A}$$

La flèche entre et la valeur est négative : en réalité, le courant sort du nœud.

Variante :

$$i_1 + i_2 + i_3 = 0$$

$$i_3 = -1 \text{ A}$$

En réalité, seul $i_2$ entre dans le nœud.

#### Résultat

$i_3 = -3$ A ; variante : $i_3 = -1$ A.

#### Erreur et correction

- **Erreur :** courant négatif d'abord lu comme entrant. Variante : équation $i_2 + i_3 = i_1$ posée d'après le sens réel, avec $i_1$ négatif, ce qui compte le signe deux fois.
- **Correction :** équation posée avec les flèches seulement, $i_1 + i_2 + i_3 = 0$.
- **À retenir :** les flèches donnent l'équation, le signe du résultat donne le sens réel.

### Exercice 3 : tension aux bornes d'une résistance

**Source :** Fabrice Sincère, chapitre 1, exemple de la loi des branches
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Une pile de fem 9 V alimente une ampoule de 6 V à travers une résistance. Calculer la tension aux bornes de la résistance.

#### Résolution

Ampoule entre B et C : $u_{BC} = 6$ V. Entre P et A, et entre C et N, il n'y a que du fil : $u_{PA} = u_{CN} = 0$ V.

$$u_{PN} = u_{PA} + u_{AB} + u_{BC} + u_{CN}$$

$$u_{AB} = 3 \text{ V}$$

#### Résultat

$u_{AB} = 3$ V.

### Exercice 4 : ordre de grandeur de la tension mortelle

**Source :** Fabrice Sincère, chapitre 1, application numérique
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Calculer l'ordre de grandeur de la tension mortelle pour l'homme, sachant que le corps humain a une résistance d'environ 1 000 Ω. (Courant mortel donné plus tôt dans le cours : 50 mA.)

#### Résolution

$$U = R \times I = 1\,000 \times 0{,}05 = 50 \text{ V}$$

#### Résultat

Environ 50 V.

### Exercice 5 : loi des nœuds, charge et nombre d'électrons

**Source :** exercice d'entraînement
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Quatre branches se rejoignent en un nœud. Les flèches de $i_1$ et $i_3$ entrent dans le nœud, celles de $i_2$ et $i_4$ en sortent. $i_1 = 500$ mA, $i_2 = 0{,}7$ A, $i_3 = -100$ mA.

1. Dire si $i_1$, $i_2$ et $i_3$ entrent ou sortent en réalité.
2. Écrire la loi des nœuds et calculer $i_4$.
3. Le courant de la branche 4 entre-t-il ou sort-il en réalité ?
4. Quelle charge traverse la branche 4 en 2 minutes ?
5. Combien d'électrons cela fait-il ?

#### Résolution

**1.** $i_1$ entre, $i_2$ sort, $i_3$ sort.

**2.**

$$i_1 + i_3 = i_2 + i_4$$

$$i_4 = -0{,}3 \text{ A}$$

**3.** Il entre.

**4.** 0,3 coulomb par seconde pendant 2 minutes :

$$Q = 36 \text{ C}$$

**5.**

$$\frac{36}{1{,}6 \times 10^{-19}} = 22{,}5 \times 10^{19}$$

#### Résultat

$i_4 = -0{,}3$ A ; $Q = 36$ C ; $22{,}5 \times 10^{19}$ électrons.

#### Erreur et correction

- **Erreur :** question 2, première équation $i_1 + i_4 = i_2 + i_3$, sans suivre les flèches. Question 5, charge multipliée par celle d'un électron au lieu d'être divisée ($57{,}6 \times 10^{-19}$), puis $57{,}6 \times 10^{19}$ : puissances divisées, mais nombres encore multipliés.
- **Correction :** $i_1 + i_3 = i_2 + i_4$ ; charge totale divisée par la charge d'un électron.
- **À retenir :** poser l'équation avec les flèches, et vérifier que le résultat est plausible : un nombre d'électrons est énorme.
