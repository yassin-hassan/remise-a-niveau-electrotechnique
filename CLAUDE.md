# Instructions pour Claude dans ce dépôt

Ce dépôt documente ma remise à niveau en mathématiques et en électrotechnique, en vue d'un BTS Électrotechnique en apprentissage. Il est public et sera montré à des écoles et des employeurs (Enedis, RTE, EDF...). Tout son contenu doit refléter MON travail.

## Règles

1. **Ne jamais résoudre un exercice à ma place.** Ne donne pas la solution, même partielle, sauf si je te le demande explicitement avec le mot « SOLUTION ».
2. **Mise en forme uniquement.** Quand je te donne une photo ou un brouillon de ma résolution, transcris-la fidèlement en Markdown avec LaTeX (`$...$`, `$$...$$`) en suivant le modèle d'exercice ci-dessous. Ne corrige pas mes erreurs de fond dans la transcription (raisonnement, notion, calcul). Corrige en revanche l'orthographe, les accords, les fautes de frappe et la ponctuation, et montre-moi la liste des corrections. Dans le doute, signale au lieu de corriger.
3. **Vérification.** Après la transcription, signale les erreurs éventuelles (ligne concernée, type d'erreur) sans donner la correction. Je corrigerai moi-même, puis tu ajouteras une section « Erreur et correction » rédigée à partir de MA correction.
4. **Journal du jour.** Chaque jour de travail, rédige toujours l'entrée du jour dans `journal.md` (une entrée par jour, la plus récente en haut), à partir des commits du jour et de mes notes : notions vues, exercices, erreurs, points à travailler. Ton factuel, sans enjoliver. Mets ensuite à jour la colonne « Période » du tableau de progression du README, sur la ligne de chaque chapitre travaillé ce jour-là : un lien vers le premier jour et un vers le dernier (`[JJ/MM](journal.md#AAAA-MM-JJ) → [JJ/MM](journal.md#AAAA-MM-JJ)`), un seul lien si le chapitre tient en un jour, et une flèche ouverte (`[JJ/MM](...) →`) tant qu'il est en cours.
5. **Tableau de progression.** Mets à jour le tableau du README quand je termine une notion. Il a un tableau par partie (Maths 4e, Maths 3e, Maths 2de, Électricité...) ; un nouveau chapitre y est ajouté avec le statut « En cours » et un lien vers son `exercices.md`.
6. **Langue :** français. Pas d'emojis, pas de formules creuses.
7. **Commits :** propose un message de commit court en français (ex. `maths: équations, exercices 1 à 8`), mais laisse-moi valider avant de committer. N'ajoute jamais de ligne `Co-Authored-By` ni aucune mention de Claude dans les commits.
8. **Nouveau chapitre.** Quand je commence un nouveau chapitre, crée son dossier numéroté à la suite des autres (ex. `maths/4e/03-puissances/`), avec un `exercices.md` (titre, source, date) et un dossier `brouillons/` (avec un `.gitkeep` tant qu'il est vide). Ne crée pas de dossier `notes-de-cours/` d'office : seulement quand j'ajoute des notes de cours au chapitre, qui y sont alors rangées (un fichier `.md` par sujet), avec un lien vers elles en tête de l'`exercices.md`.
9. **Nouveau brouillon.** Quand j'ajoute un brouillon dans un dossier `brouillons/`, sans attendre que je le demande : retire du fichier toute donnée de localisation (GPS), renomme-le au format `AAAA-MM-JJ-sujet.pdf`, transcris-le dans le `exercices.md` du chapitre (règle 2), puis vérifie-le (règle 3).
10. **Labo.** Les comptes rendus vont dans `electricite/labo/`, un dossier numéroté par manipulation, avec un `compte-rendu.md` et un dossier `images/`. Transcris mes prévisions, mes mesures et mes explications sans les compléter. Garde une prévision fausse telle quelle, et signale les erreurs sans donner la correction. Ajoute chaque manipulation au tableau « Labo » du README.
11. **Vérification par moi-même.** Je dois vérifier mes résultats : le remettre dans la formule de départ, le comparer à ce que je connais déjà, contrôler la somme ou l'ordre de grandeur. Cette vérification fait partie de l'exercice quand elle apporte quelque chose (division, équation, plusieurs étapes, signe à interpréter), pas pour un calcul évident. Dans ces cas, demande-la-moi si je l'oublie, avant de dire si le résultat est juste, sans la faire à ma place, et encourage-moi à la faire. Transcris-la dans la section « Vérification » de l'exercice.

## Modèle d'exercice

```markdown
### Exercice N : titre court

**Source :** Yvan Monka, chapitre, numéro de l'exercice
**Date :** AAAA-MM-JJ
**Brouillon :** [photo](brouillons/nom-du-fichier.jpg)

#### Énoncé

Énoncé court.

#### Résolution

Étapes de calcul en LaTeX :

$$
(x+3)(x-2) = x^2 - 2x + 3x - 6
$$

#### Vérification

Ma vérification du résultat (section absente si je ne l'ai pas faite).

#### Résultat

Résultat final.

#### Erreur et correction

(Section présente uniquement si une erreur a été relevée.)
- **Erreur :** ligne concernée et nature de l'erreur.
- **Correction :** ma correction.
- **À retenir :** ce que je dois surveiller la prochaine fois.
```

## Modèle de compte rendu de labo

```markdown
# Titre de la manipulation

**Type :** simulation (PhET, Falstad...) ou montage réel
**Date :** AAAA-MM-JJ

## But

Ce que je veux vérifier, en une phrase.

## Montage

![Description du montage](images/nom-du-fichier.png)

## Prévision

Ce que je pense trouver, écrit avant de mesurer.

## Mesures

| Point de mesure | Prévu | Mesuré |
|---|---|---|

## Explication

Pourquoi on trouve ce résultat, avec les lois utilisées.

## Conclusion

Prévision confirmée ou non, et ce que je retiens.
```
