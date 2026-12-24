# Lampes en série

**Type :** simulation (PhET, kit de construction de circuits en courant continu)
**Date :** 2026-12-24

## But

Voir en pratique la théorie vue dans mes fiches, sur un circuit avec deux lampes en série : la loi des mailles, l'unicité du courant et la loi d'Ohm.

## Montage

Une pile de 9 V, un interrupteur et deux lampes identiques de 10 Ω en série. Dans le sens conventionnel, le courant sort de la borne + (orange), traverse L1 (à gauche), puis L2 (en bas), puis l'interrupteur, et revient à la borne -.

![Circuit ouvert : pile, L1 à gauche, L2 en bas, interrupteur ouvert à droite](images/circuit-ouvert.png)

## Prévision

1. **Tension des lampes :** L1 prend la moitié, donc 4,5 joules par coulomb, et L2 aussi : 4,5 V chacune.
2. **Intensité :** il n'y a qu'une seule branche, donc l'intensité est unique : $I_A = I_B = I_C$. Avec la loi d'Ohm : 0,45 A partout.
3. **Tension d'un fil :** 0 V, car on ne passe par aucun générateur ni récepteur entre les deux bouts du même fil.
4. **Intensité avec une seule lampe :** première réponse, « la même », car la charge ne change jamais. Après réflexion : plus grande, 2 fois, soit 0,9 A.
5. **Sens des électrons :** ils sortent de la pile par la droite (borne -).
6. **Puissance de L1 avec une seule lampe :** le double.

## Mesures

Avec les deux lampes :

| Point de mesure | Prévu | Mesuré |
|---|---|---|
| Tension de la pile | 9 V | 9,00 V |
| Tension de L1 | 4,5 V | 4,50 V |
| Tension de L2 | 4,5 V | 4,50 V |
| Tension du fil entre L1 et L2 | 0 V | 0,00 V |
| Potentiel avant L1 (borne - comme référence) | 9 V | 9 V |
| Potentiel entre L1 et L2 | 4,5 V | 4,50 V |
| Potentiel après L2 | 0 V | 0 V |
| Intensité avant L1 | 0,45 A | 0,45 A |
| Intensité entre L1 et L2, et après L2 | 0,45 A | non mesurée |

![Mesure de la tension de L1 : 4,50 V](images/tension-l1.png)

Avec une seule lampe, L2 étant remplacée par un fil :

| Point de mesure | Prévu | Mesuré |
|---|---|---|
| Tension de la pile | 9 V | 9,00 V |
| Intensité | 0,9 A | 0,90 A |

![Une seule lampe : 9,00 V aux bornes de la pile et 0,90 A](images/une-seule-lampe.png)

Observations : les deux lampes en série brillent pareil. Les électrons sortent de la pile par la borne -. Seule dans le circuit, L1 brille plus.

## Explication

Sans L2, il y a moins de résistance dans le circuit : le courant est moins freiné et l'intensité augmente. La tension aux bornes de L1 augmente aussi : L1 reçoit plus de joules par coulomb qui la traverse.

L1 brille plus fort parce que sa puissance a augmenté. La tension et l'intensité ont toutes les deux doublé, donc la puissance a quadruplé, et non doublé comme prévu.

## Conclusion

Les prévisions sur les tensions et l'intensité sont confirmées par les mesures. Deux réponses étaient fausses au départ : l'intensité « la même » avec une seule lampe, et la puissance de L1 « le double ».

J'ai une meilleure compréhension de la tension et de l'intensité, et la différence entre charge et énergie est plus visuelle maintenant. C'est en faisant des exercices comme celui-ci que je vois si j'ai vraiment compris. Je me rapproche, mais je dois encore m'exercer.
