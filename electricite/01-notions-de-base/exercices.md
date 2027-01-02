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

### Exercice 6 : loi des nœuds, un courant négatif

**Source :** exercice d'entraînement
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Trois branches se rejoignent en un nœud. Les flèches de $i_2$ et $i_3$ entrent dans le nœud, celle de $i_1$ en sort. $i_1 = 2$ A et $i_2 = -500$ mA.

1. Écrire la loi des nœuds.
2. Calculer $i_3$.
3. Dire quels courants entrent et sortent en réalité.

#### Résolution

**1.**

$$i_2 + i_3 = i_1$$

**2.**

$$i_3 = 2{,}5 \text{ A}$$

**3.** $i_2$ sort, $i_3$ entre, $i_1$ sort.

#### Résultat

$i_3 = 2{,}5$ A.

### Exercice 7 : durée de charge d'une batterie et nombre d'électrons

**Source :** exercice d'entraînement
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Une batterie de téléphone se charge avec un courant de 2 A. Pendant la charge, elle reçoit 14 400 C.

1. Combien de temps la charge a-t-elle duré, en secondes ?
2. Combien d'heures cela fait-il ?
3. Combien d'électrons cela fait-il ?

#### Résolution

**1.** 2 A, c'est 2 coulombs par seconde. La charge dure 7 200 s.

**2.** 2 h.

**3.** Chaque électron apporte une charge de $1{,}6 \times 10^{-19}$ C. Je divise la charge totale par la charge que chaque électron apporte :

$$\frac{14\,400}{1{,}6 \times 10^{-19}} = 9 \times 10^{22}$$

#### Résultat

7 200 s, soit 2 h ; $9 \times 10^{22}$ électrons.

### Exercice 8 : loi des mailles

**Source :** exercice d'entraînement
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Une pile alimente deux résistances en série : $R_1$ entre A et B, $R_2$ entre B et C. $u_{PN} = 12$ V et $u_{BC} = 4{,}5$ V. Les fils PA et CN sont parfaits.

1. Écrire la loi des mailles avec les lettres.
2. Calculer $u_{AB}$.

#### Résolution

**1.**

$$u_{PN} + u_{NC} + u_{CB} + u_{BA} + u_{AP} = 0$$

**2.** $u_{BC} = 4{,}5$ V, donc $u_{CB} = -4{,}5$ V.

$$12 + 0 - 4{,}5 + u_{BA} + 0 = 0$$

$$u_{BA} = -7{,}5 \text{ V}$$

#### Résultat

$u_{AB} = 7{,}5$ V.

#### Erreur et correction

- **Erreur :** calcul de $u_{BA}$, l'équation étant juste. $-4{,}5$ V au premier essai (la valeur de $u_{CB}$), puis $-8{,}5$ V.
- **Correction :** équation écrite avec les valeurs, puis $u_{BA} = -7{,}5$ V.
- **À retenir :** écrire la ligne avec les valeurs avant de calculer, et vérifier que la somme donne 0.

### Exercice 9 : nœud, maille et charge

**Source :** exercice d'entraînement
**Date :** 2026-12-27
**Brouillon :** aucun, fait à l'oral

#### Énoncé

Une pile alimente $R_1$ (entre P et A), puis $R_2$ et $R_3$, toutes les deux branchées entre A et B. B est relié à N par un fil parfait. $u_{PN} = 9$ V et $u_{PA} = 3$ V. $i_1 = 0{,}5$ A traverse $R_1$ de P vers A, $i_2 = 200$ mA traverse $R_2$ de A vers B, $i_3$ traverse $R_3$ de A vers B.

1. Calculer $i_3$.
2. Calculer $u_{AB}$.
3. Quelle charge traverse $R_3$ en 10 minutes ?
4. Quelle est la tension aux bornes de $R_3$ ?

#### Résolution

**1.**

$$i_1 = i_2 + i_3$$

$$i_3 = 0{,}3 \text{ A}$$

**2.** Parcours N, P, A, B, N :

$$u_{PN} + u_{AP} + u_{BA} + u_{NB} = 0$$

$$u_{AB} = 6 \text{ V}$$

**3.**

$$Q = 180 \text{ C}$$

**4.** $R_3$ est branchée entre A et B, et $u_{AB} = 6$ V est déjà calculée.

#### Résultat

$i_3 = 0{,}3$ A ; $u_{AB} = 6$ V ; $Q = 180$ C ; 6 V aux bornes de $R_3$.

#### Erreur et correction

- **Erreur :** question 2, dernier terme de la maille écrit $u_{BN}$ au lieu de $u_{NB}$.
- **Correction :** $u_{NB}$.
- **À retenir :** quand on parcourt la maille, la lettre d'arrivée s'écrit en premier.

### Exercice 10 : circuit à deux mailles, fait seul

**Source :** exercice d'entraînement
**Date :** 2026-12-28
**Brouillon :** aucun

#### Énoncé

Une pile alimente $R_1$ (entre P et A). $R_2$ est branchée entre A et N. $R_3$ (entre A et B) et $R_4$ (entre B et N) forment une deuxième branche entre A et N. $u_{PN} = 12$ V, $u_{AP} = -5$ V, $u_{BN} = 3$ V. $i_1 = 400$ mA traverse $R_1$ de P vers A, $i_2 = 0{,}25$ A traverse $R_2$ de A vers N, $i_3$ traverse $R_3$ de A vers B.

1. Calculer $i_3$.
2. Calculer $u_{AN}$.
3. Calculer $u_{AB}$.
4. Calculer $R_2$.
5. Quelle charge traverse $R_3$ en 5 minutes ?

#### Résolution

**1.** $i_3 = 0{,}15$ A

**2.** $u_{AN} = 7$ V

**3.** $u_{PN} + u_{AP} + u_{BA} + u_{BN} = 0$, d'où $u_{AB} = 10$ V

**4.** $R_2 = 28 \ \Omega$

**5.** $Q = 45$ C

#### Résultat

$i_3 = 0{,}15$ A ; $u_{AN} = 7$ V ; $u_{AB} = 4$ V après correction ; $R_2 = 28 \ \Omega$ ; $Q = 45$ C.

#### Erreur et correction

- **Erreur :** question 3, dernier terme de la maille écrit $u_{BN}$ au lieu de $u_{NB}$, comme dans l'exercice 9. D'où $u_{AB} = 10$ V.
- **Correction :** $u_{NB}$, puis $u_{AB} = 4$ V.
- **À retenir :** vérifier le dernier terme de la maille, celui qui ramène au point de départ.

### Exercice 11 : différence de potentiel entre deux branches

**Source :** exercice d'entraînement
**Date :** 2026-12-28
**Brouillon :** aucun

#### Énoncé

Une pile alimente deux branches en dérivation entre P et N : $R_1$ (entre P et A) puis $R_2$ (entre A et N) ; $R_3$ (entre P et B) puis $R_4$ (entre B et N). A et B ne sont pas reliés. $u_{PN} = 24$ V, $u_{PA} = 14$ V, $u_{NB} = -16$ V. La pile débite 0,5 A. $i_1 = 200$ mA traverse $R_1$ puis $R_2$, $i_2$ traverse $R_3$ puis $R_4$.

1. Calculer $i_2$.
2. Calculer $u_{AN}$.
3. Calculer $u_{AB}$. Lequel des points A et B a le potentiel le plus haut ?
4. Calculer $R_2$.
5. En combien de minutes 90 C traversent-ils $R_3$ ?

#### Résolution

**1.** $i_2 = 0{,}3$ A

**2.** $u_{AN} = 10$ V

**3.** $u_{AB} = -6$ V. B a un potentiel plus élevé que A.

**4.** $R_2 = 50 \ \Omega$

**5.** 5 min

#### Résultat

$i_2 = 0{,}3$ A ; $u_{AN} = 10$ V ; $u_{AB} = -6$ V ; $R_2 = 50 \ \Omega$ ; 5 min.

#### Erreur et correction

- **Erreur :** question 3, A d'abord donné comme le point au potentiel le plus haut, par intuition. Question 5, 7,5 min au premier essai : courant de l'autre branche ($i_1$ au lieu de $i_2$).
- **Correction :** $u_{AB}$ est négative, donc B a le potentiel le plus élevé ; 5 min.
- **À retenir :** se fier au signe, pas à l'intuition. Repérer sur le schéma le courant qui traverse le composant avant de calculer.

### Exercice 12 : tension calculée à partir des potentiels

**Source :** exercice d'entraînement
**Date :** 2026-12-28
**Brouillon :** aucun

#### Énoncé

La référence est $v_N = 0$ V.

1. $u_{CN} = 5$ V et $u_{ND} = -8$ V. Calculer $u_{CD}$.
2. $u_{NE} = -4$ V et $u_{FN} = 9$ V. Calculer $u_{EF}$.

#### Résolution

**1.** $-8 - 5 = -13$ V

**2.** $u_{EF} = -5$ V

#### Résultat

$u_{CD} = -3$ V après correction ; $u_{EF} = -5$ V.

#### Erreur et correction

- **Erreur :** question 1, $u_{ND} = -8$ V utilisée comme si c'était le potentiel de D.
- **Correction :** $u_{CD} = -3$ V.
- **À retenir :** quand N est la première lettre, retourner la tension avant de s'en servir.

### Exercice 13 : circuit à deux branches, flèches, mailles et potentiels

**Source :** exercice d'entraînement
**Date :** 2026-12-29, fini le 2026-12-30
**Brouillon :** [photo](brouillons/2026-12-30-mailles-noeud.pdf) ; premiers essais du schéma : [1](brouillons/2026-12-29-mailles-noeud-fleches-1.pdf), [2](brouillons/2026-12-29-mailles-noeud-fleches-2.pdf), [3](brouillons/2026-12-29-mailles-noeud-fleches-3.pdf)

#### Énoncé

Une pile ($u_{PN} = 24$ V) alimente $R_1$ (entre P et A). En A, le courant $I_1$ se partage : $I_2$ traverse $R_2$ (entre A et C) puis $R_5$ (entre C et N), $I_3$ traverse $R_3$ (entre A et B) puis $R_4$ (entre B et N). $R_1 = 12 \ \Omega$, $R_2 = 20 \ \Omega$, $R_3 = 40 \ \Omega$, $I_1 = 0{,}5$ A, $I_2 = 0{,}3$ A.

1. Dessiner et nommer les flèches de tension, pour que toutes les tensions soient positives.
2. Calculer $I_3$.
3. Calculer $u_{PA}$.
4. Écrire la loi des mailles pour la boucle P, A, C, N, puis trouver $u_{CN}$.
5. Calculer $u_{BN}$.
6. Calculer $u_{BC}$. Lequel des deux points a le potentiel le plus élevé ?
7. Calculer $R_4$ et $R_5$.
8. Combien de minutes faut-il pour que 90 C traversent $R_4$ ?

#### Résolution

**1.** Voir le schéma : $u_{PN}$, $u_{PA}$, $u_{AC}$, $u_{CN}$, $u_{AB}$, $u_{BN}$.

**2.**

$$I_1 = I_2 + I_3$$

$$0{,}5 = 0{,}3 + I_3$$

$$I_3 = 0{,}5 - 0{,}3 = 0{,}2 \text{ A}$$

**3.**

$$u_{PA} = R_1 \times I_1 = 12 \times 0{,}5 = 6 \text{ V}$$

**4.**

$$u_{AC} = R_2 \times I_2 = 20 \times 0{,}3 = 6 \text{ V}$$

$$u_{PN} = u_{PA} + u_{AC} + u_{CN}$$

$$24 = 6 + 6 + u_{CN}$$

$$u_{CN} = 24 - 12 = 12 \text{ V}$$

**5.**

$$u_{AB} = R_3 \times I_3 = 40 \times 0{,}2 = 8 \text{ V}$$

$$u_{PN} = u_{PA} + u_{AB} + u_{BN}$$

$$24 = 6 + 8 + u_{BN}$$

$$u_{BN} = 10 \text{ V}$$

**6.** $u_{BC} = v_B - v_C$. On sait que $v_B = 10$ V et que :

$$u_{CN} = v_C - v_N$$

$$12 = v_C - 0$$

$$v_C = 12 \text{ V}$$

Donc :

$$u_{BC} = 10 - 12 = 2 \text{ V}$$

$v_C$ est plus élevé.

**7.** $u = Ri$, donc $R = \frac{u}{i}$.

$$R_4 = \frac{u_{BN}}{I_3} = \frac{10}{0{,}2} = 50 \ \Omega$$

$$R_5 = \frac{u_{CN}}{I_2} = \frac{12}{0{,}3} = 40 \ \Omega$$

**8.** Temps pour qu'une charge de 90 C traverse $R_4$ :

$$I_3 = 0{,}2 \text{ A} = \frac{0{,}2 \text{ C}}{1 \text{ s}}$$

$$0{,}2x = 90$$

$$x = \frac{90}{0{,}2} = 450$$

$$\frac{90 \text{ C}}{450 \text{ s}} = \frac{90 \text{ C}}{7{,}5 \text{ min}}$$

#### Vérification

**4.** $v_C = 12$ V est cohérent : le potentiel baisse par rapport à P, puis A.

$$u_{PA} = v_P - v_A \quad \text{donc} \quad 6 = 24 - 18 \quad \text{et} \quad v_A = 18$$

**5.**

$$u_{AB} = v_A - v_B \quad \text{donc} \quad 8 = 18 - v_B \quad \text{et} \quad v_B = 10 \text{ V}$$

$$u_{BN} = v_B - v_N \quad \text{donc} \quad 10 = 10 - 0$$

**6.** $v_B = 10$ et $v_C = 12$, donc $v_C > v_B$. On voit que $R_3 > R_2$ et que $I_3 < I_2$.

**7.** $R_4 = 50 \ \Omega$ : bien plus grand.

$$u_{BN} = R_4 \times I_3 = 50 \times 0{,}2 = 10$$

$$u_{CN} = R_5 \times I_2 = 40 \times 0{,}3 = 12$$

#### Résultat

$I_3 = 0{,}2$ A ; $u_{PA} = 6$ V ; $u_{CN} = 12$ V ; $u_{BN} = 10$ V ; $u_{BC} = -2$ V après correction, C a le potentiel le plus élevé ; $R_4 = 50 \ \Omega$ ; $R_5 = 40 \ \Omega$ ; 7,5 min.

#### Erreur et correction

- **Erreur :** question 6, signe oublié : $10 - 12$ écrit égal à $2$ V. Sur les premiers schémas (29/12), flèches des tensions $u_{BN}$ et $u_{CN}$ mal orientées ou mal nommées. Vérification de la question 6 : $R_3 > R_2$ et $I_3 < I_2$ ne suffisent pas pour conclure, car les deux effets s'opposent.
- **Correction :** $u_{BC} = -2$ V. Les deux tensions $u_{BN}$ et $u_{CN}$ sont prises par rapport à N, qui est à 0 V : elles donnent directement les potentiels à comparer. Flèches et noms justes sur le schéma du 30/12.
- **À retenir :** comparer le signe de la tension avec la conclusion : si C est plus élevé que B, $u_{BC}$ est négative.

### Exercice 14 : sens des flèches et loi des mailles

**Source :** exercice d'entraînement
**Date :** 2026-12-29
**Brouillon :** [photo](brouillons/2026-12-29-mailles-pile-a-droite.pdf), questions 4 et 8 en partie à l'oral, avec des indications

#### Énoncé

Une pile de 12 V, placée à droite du schéma (borne + en P, borne − en N), alimente en série $R_1$ (entre P et A), $R_2$ (entre A et B) et $R_3$ (entre B et N). $I = 0{,}5$ A, $R_1 = 4 \ \Omega$, $R_2 = 10 \ \Omega$.

1. Dessiner le sens du courant.
2. Dessiner les flèches de tension de façon que les quatre tensions soient positives.
3. Nommer chaque tension.
4. Pourquoi peut-on écrire N à la sortie de $R_3$ ?
5. Calculer les tensions aux bornes de $R_1$ et de $R_2$.
6. Écrire la loi des mailles, puis trouver la tension aux bornes de $R_3$.
7. Calculer $R_3$.
8. La flèche de $R_1$ est dessinée dans l'autre sens. Quel nom et quelle valeur faut-il écrire ? Est-ce faux ?

#### Résolution

**1, 2 et 3.** Voir le schéma : $u_{PN}$, $u_{PA}$, $u_{AB}$, $u_{BN}$.

**4.** J'ai le droit car il n'y a pas de composant entre cette partie et N, c'est que du fil, donc la tension est la même.

**5.**

$$u_{PA} = 0{,}5 \times 4 = 2 \text{ V}$$

$$u_{AB} = 0{,}5 \times 10 = 5 \text{ V}$$

**6.**

$$u_{PN} = u_{PA} + u_{AB} + u_{BN}$$

$$12 = 2 + 5 + u_{BN}$$

$$12 = 7 + 5$$

$$u_{BN} = 5 \text{ V}$$

**7.**

$$u_{BN} = R_3 \times I$$

$$5 = R_3 \times 0{,}5$$

$$\frac{5}{0{,}5} = 10 \ \Omega$$

($2{,}5 \ \Omega$ d'abord, barré.)

**8.** $u_{AP} = -2$ V. Non, ce n'est pas faux.

#### Vérification

**8.** Avec $v_N = 0$ :

$$u_{PN} = v_P - v_N \quad \text{d'où} \quad v_P = 12$$

$$u_{PA} = v_P - v_A = 2$$

$$12 - v_A = 2$$

$$-v_A = 2 - 12 = -10$$

$$v_A = 10 \text{ V}$$

$$u_{AP} = v_A - v_P = 10 - 12 = -2$$

P est plus élevé de 2 V.

#### Résultat

$u_{PA} = 2$ V ; $u_{AB} = 5$ V ; $u_{BN} = 5$ V ; $R_3 = 10 \ \Omega$ après correction ; $u_{AP} = -2$ V.

#### Erreur et correction

- **Erreur :** question 7, $2{,}5 \ \Omega$ au premier essai, puis $R = \frac{U}{I} = \frac{5}{0{,}5} = 2{,}5$ : formule juste, division fausse. Question 4, « tension » écrit à la place de « potentiel ».
- **Correction :** $R_3 = 10 \ \Omega$. Sur un même fil, c'est le potentiel qui est le même.
- **À retenir :** diviser par un nombre plus petit que 1 donne un résultat plus grand. Vérifier chaque résultat avec $U = R \times I$.

### Exercice 15 : deux branches qui se rejoignent

**Source :** exercice d'entraînement
**Date :** 2027-01-02
**Brouillon :** [scan](brouillons/2027-01-02-branches-qui-se-rejoignent.pdf)

#### Énoncé

Une pile ($u_{PN} = 20$ V) débite $I = 0{,}6$ A. En P, le courant se partage : $I_1$ traverse $R_1$ (entre P et A) puis $R_2$ (entre A et B), $I_2$ traverse $R_3$ (entre P et C) puis $R_4$ (entre C et B). Les deux branches se rejoignent en B, et $R_5$ est placée entre B et N. $I_1 = 0{,}4$ A, $R_1 = 20 \ \Omega$, $R_4 = 25 \ \Omega$, $R_5 = 10 \ \Omega$.

1. Dessiner le sens des courants, puis les flèches de tension, pour que toutes les tensions soient positives. Les nommer.
2. Calculer $I_2$.
3. Quel courant traverse $R_5$ ? Justifier.
4. Calculer $u_{BN}$ et $u_{PA}$.
5. Écrire la loi des mailles pour la boucle P, A, B, N, puis trouver $u_{AB}$.
6. Calculer $u_{CB}$, puis trouver $u_{PC}$ avec une autre maille.
7. Calculer $R_2$ et $R_3$.
8. Calculer $u_{CA}$. Lequel des points A et C a le potentiel le plus élevé ?
9. Combien de minutes faut-il pour que 72 C traversent $R_1$ ?

#### Résolution

**1.** Voir le schéma : $u_{PN}$, $u_{PA}$, $u_{AB}$, $u_{PC}$, $u_{CB}$, $u_{BN}$.

**2.**

$$I = I_1 + I_2$$

$$0{,}6 = 0{,}4 + I_2$$

$$I_2 = 0{,}2 \text{ A}$$

**3.** $I = 0{,}6$ A traverse $R_5$, car la loi des nœuds nous dit que la somme des intensités rentrantes = somme des intensités sortantes.

**4.**

$$u_{PA} = R_1 \times I_1 = 20 \times 0{,}4 = 8 \text{ V}$$

$$u_{BN} = R_5 \times I = 10 \times 0{,}6 = 6 \text{ V}$$

**5.**

$$u_{PN} = u_{PA} + u_{AB} + u_{BN}$$

$$20 = 8 + 6 + u_{AB}$$

$$20 - 14 = u_{AB}$$

$$u_{AB} = 6 \text{ V}$$

**6.**

$$u_{CB} = R_4 \times I_2 = 25 \times 0{,}2 = 5 \text{ V}$$

$$u_{PN} = u_{PC} + u_{CB} + u_{BN}$$

$$20 = u_{PC} + 5 + 6$$

$$u_{PC} = 20 - 11 = 9 \text{ V}$$

**7.**

$$R_2 = \frac{u_{AB}}{I_1} = \frac{6}{0{,}4} = 15 \ \Omega$$

$$R_3 = \frac{u_{PC}}{I_2} = \frac{9}{0{,}2} = 45 \ \Omega$$

**8.**

$$u_{PA} = v_P - v_A \qquad 8 = 20 - v_A \qquad v_A = 12 \text{ V}$$

$$u_{PC} = v_P - v_C \qquad 9 = 20 - v_C \qquad v_C = 11 \text{ V}$$

$$u_{CA} = v_C - v_A = 11 - 12 = -1 \text{ V}$$

$v_A$ est le plus élevé.

**9.**

$$I_1 = 0{,}4 \text{ A} = \frac{0{,}4 \text{ C}}{1 \text{ s}}$$

Multiplié par 180 :

$$\frac{72 \text{ C}}{180 \text{ s}} = \frac{72 \text{ C}}{3 \text{ min}}$$

#### Vérification

- Question 5 : $6 + 6 + 8 = 20$.
- Question 7 : $15 \times 0{,}4 = 6$ et $45 \times 0{,}2 = 9$, comme trouvé.
- Question 8, par un autre chemin (en passant par B), faite après coup avec des indications : $u_{CA} = u_{CB} + u_{BA} = 5 - 6 = -1$ V.

#### Résultat

$I_2 = 0{,}2$ A ; $0{,}6$ A dans $R_5$ ; $u_{BN} = 6$ V ; $u_{PA} = 8$ V ; $u_{AB} = 6$ V ; $u_{CB} = 5$ V ; $u_{PC} = 9$ V ; $R_2 = 15 \ \Omega$ ; $R_3 = 45 \ \Omega$ ; $u_{CA} = -1$ V, A au potentiel le plus élevé ; 3 minutes.

#### Erreur et correction

- **Erreur :** vérification de la question 8, premier essai $u_{CA} = 6 + 5 = 11$ V : $u_{AB}$ utilisée à la place de $u_{BA}$. Le désaccord avec le premier calcul ($-1$ V) a révélé l'erreur.
- **Correction :** $u_{CA} = u_{CB} + u_{BA} = 5 - 6 = -1$ V.
- **Cause, trouvée en discutant de cette vérification :** je lisais la maille à l'envers. Pour $u_{PN}$, je partais de P, dans le sens de la flèche du courant, alors que la flèche de tension part de N et pointe vers P. De P à N, toutes les flèches de tension sont dans le même sens : le résultat restait juste et l'erreur ne se voyait pas. Entre C et A, les flèches de $u_{CB}$ et de $u_{AB}$ se font face par rapport à B : il faut un signe $-$.
- **Avec la bonne lecture :** pour $u_{CA}$, je pars de A et je vais à C. Flèche de $u_{AB}$ contre mon sens, flèche de $u_{CB}$ dans mon sens : $u_{CA} = -u_{AB} + u_{CB} = -6 + 5 = -1$ V. Dans l'autre sens, $u_{AC} = -u_{CB} + u_{AB} = -5 + 6 = 1$ V.
- **À retenir :** je pars de la 2e lettre de la tension cherchée et je vais à la 1re. Je mets un $-$ devant la tension dont la flèche est contre mon sens, un $+$ devant celle dont la flèche est dans mon sens. Une tension existe entre deux points quelconques, même sans composant entre eux.

### Exercice 16 : tension entre deux branches, par deux chemins

**Source :** exercice d'entraînement
**Date :** 2027-01-02
**Brouillon :** [scan](brouillons/2027-01-02-tension-entre-deux-branches.pdf)

#### Énoncé

Une pile alimente deux branches en dérivation entre P et N : $R_1$ (entre P et A) puis $R_2$ (entre A et N) ; $R_3$ (entre P et C) puis $R_4$ (entre C et N). A et C ne sont pas reliés. $u_{PN} = 24$ V, $u_{PA} = 10$ V, $u_{CN} = 9$ V.

1. Dessiner les flèches de tension, pour que toutes les tensions soient positives.
2. Calculer $u_{AN}$ et $u_{PC}$.
3. Calculer $u_{AC}$ en passant par N.
4. Vérifier en recalculant $u_{AC}$ en passant par P.
5. Lequel des points A et C a le potentiel le plus élevé ?

#### Résolution

**1.** Voir le schéma : $u_{PN}$, $u_{PA}$, $u_{AN}$, $u_{PC}$, $u_{CN}$, et la flèche de $u_{AC}$ entre les deux branches.

**2.**

$$u_{PN} = u_{CN} + u_{PC}$$

$$24 = 9 + u_{PC}$$

$$u_{PC} = 24 - 9 = 15 \text{ V}$$

$$u_{PN} = u_{AN} + u_{PA}$$

$$24 = u_{AN} + 10$$

$$u_{AN} = 14 \text{ V}$$

**3.**

$$u_{AC} = -u_{CN} + u_{AN}$$

$$u_{AC} = -9 + 14$$

$$u_{AC} = 5 \text{ V}$$

**5.**

$$u_{AN} = v_A - v_N \qquad 14 = v_A - 0 \qquad v_A = 14 \text{ V}$$

$$u_{AC} = v_A - v_C \qquad 5 = 14 - v_C \qquad v_C = 9 \text{ V}$$

Donc $v_A > v_C$.

#### Vérification

Question 4, en passant par P :

$$u_{AC} = u_{PC} - u_{PA}$$

$$u_{AC} = 15 - 10 = 5 \text{ V}$$

#### Résultat

$u_{AN} = 14$ V ; $u_{PC} = 15$ V ; $u_{AC} = 5$ V par les deux chemins ; A a le potentiel le plus élevé.
