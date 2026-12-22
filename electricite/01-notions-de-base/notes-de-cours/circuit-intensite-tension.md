# Circuit électrique, intensité, tension, loi des mailles, loi des nœuds

**Source :** notes personnelles, à partir d'une vidéo de cours, avant le cours de Fabrice Sincère
**Date :** 2026-12-22

### 1) Qu'est-ce qu'un circuit électrique ?

Un circuit électrique est composé d'au moins un générateur, un récepteur et des fils de connexion qui permettent de les relier. Le tout doit faire une boucle fermée.

Dipôle : élément d'un circuit électrique possédant deux bornes.

### 2) Comment schématiser un circuit électrique ?

![Symboles des dipôles : pile, générateur, lampe, interrupteur ouvert et fermé, moteur, résistance](images/symboles-dipoles.png)

### 3) Qu'est-ce qu'un courant électrique ?

Le courant électrique correspond au déplacement des particules chargées à l'intérieur d'un conducteur dans un même sens. Ce déplacement est imposé par le générateur.

Sens conventionnel du courant : à l'extérieur d'un générateur, le courant électrique circule de la borne positive vers la borne négative.

#### Circuit en série

Les dipôles se suivent les uns à la suite des autres. Ils ne forment qu'une seule boucle de courant. Cela implique que si cette boucle est ouverte, alors le courant ne circule plus dans le circuit.

#### Dipôles en dérivation

Un dipôle est en dérivation avec un autre quand leurs bornes sont reliées aux deux mêmes nœuds : une borne de chacun au premier nœud, et l'autre borne de chacun au second.
Deux dipôles branchés en dérivation fonctionnent indépendamment l'un de l'autre quand on retire ou éteint l'un d'eux, mais pas en cas de court-circuit.

- Nœud : un nœud est un point du circuit où se rejoignent au moins trois fils électriques.
- Branche : une branche est une partie du circuit située entre deux nœuds consécutifs. La branche qui contient le générateur est appelée la branche principale.
- Maille : une maille est une boucle fermée dans le circuit (qui ne contient pas forcément le générateur).

### 4) L'intensité électrique

L'intensité du courant (I) est une grandeur qui caractérise le débit des charges électriques dans le circuit. Elle s'exprime en ampères (A).
Autrement dit, la quantité de charge électrique traversant une surface donnée par seconde.

#### Comment mesurer l'intensité du courant ?

La mesure s'effectue avec un ampèremètre, branché en série à l'endroit où l'on souhaite connaître la valeur de l'intensité.
Pour obtenir une valeur positive, le courant doit entrer par la borne A et sortir par la borne COM.

#### Comment calculer l'intensité du courant ?

- Loi de l'unicité du courant : l'intensité est la même en tout point d'une même branche.
- Loi des nœuds : la somme des intensités arrivant au nœud est égale à la somme des intensités qui en partent.

### 5) La tension électrique

La tension électrique (U) est une grandeur qui caractérise une différence d'état électrique (potentiel) entre deux points. Plus un point manque d'électrons, plus son potentiel est élevé, plus il attire les électrons et vice versa. La tension s'exprime en volts.

#### Intuition

Aux bornes d'un générateur, la tension nous dit à quel point il pousse les électrons d'une borne à l'autre. Une pile de 9 V pousse plus fort qu'une pile de 1,5 V.

Aux bornes d'un récepteur, comme la lampe, qui ne pousse rien, la tension dit combien le niveau descend quand le courant le traverse, c'est-à-dire combien d'énergie chaque charge lui laisse. C'est cette énergie qui devient chaleur et lumière.

Dans les deux cas, la tension mesure l'énergie qu'une charge gagne ou perd en passant d'un point à l'autre. Le générateur en donne aux charges, et les récepteurs la leur prennent. 1 V veut dire que chaque coulomb de charge gagne ou perd 1 joule d'énergie entre les deux points.

Pour la représenter, on utilise une convention qui dépend de la nature du dipôle. En convention générateur, la flèche qui représente la tension est orientée dans le même sens que l'intensité. En convention récepteur, la flèche est orientée dans le sens opposé à celui de l'intensité.

#### Comment mesurer la tension électrique ?

La mesure de la tension électrique s'effectue avec un voltmètre, branché en dérivation. Pour obtenir une valeur positive, la borne V du voltmètre doit être reliée à la borne du dipôle qui a le potentiel le plus élevé, et la borne COM à l'autre. Pour un récepteur, c'est la borne par laquelle entre le courant conventionnel. Pour un générateur, c'est sa borne +.

#### Comment calculer la tension électrique ?

- Loi d'unicité de la tension : la tension aux bornes de branches en dérivation est identique.
- Loi des mailles : dans une maille orientée, la somme des tensions est nulle (égale à 0 V).

Une maille orientée est une maille pour laquelle on a défini un sens de parcours. Ce sens est libre, et le résultat n'en dépend pas. On choisit souvent le sens de la flèche de tension du générateur, pour que sa tension compte en +.
