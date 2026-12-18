# REX – Mylord Felix

## Ce que j'ai fait

| Chantier | Issue | Branche / PR | Commits |
|---|---|---|---|
| Supprimer notes.txt | #2 | chore/supprimer-notes, PR #7 | 87cb531 |
| Supprimer la branche morte test-marc | #6 (ouverte par moi) | chore/supprimer-test-marc, PR #8 | 2e4fa16, de07484 |
| Résoudre le conflit arrondi / nouvelle-tva | #1 | fix/conflit-tva, PR #12 | 285d987 (prédiction), 56c33bc, 3af0c0c, 2170691 |
| Question ouverte sur le taux de TVA | #11 (ouverte par moi) | – | – |

Revue de la PR #9 : j'ai relevé que `* @tayoark` dans CODEOWNERS rendait tayoark seul propriétaire, donc demandé en revue sur ses propres PR. J'ai proposé `* @tayoark @mylordfelix`, il a corrigé, puis j'ai approuvé.

## Le conflit (J3)

- J'ai commité ma prédiction avant toute fusion (285d987) : Git prouve l'ordre.
- Le conflit était bien sur la ligne `return` de `totalTtc()`.
- J'ai gardé l'arrondi au centime et le taux de 20 % : le passage à 5,5 % n'était justifié nulle part (commit « taux »), et je n'avais pas la réponse du commanditaire. J'ai ouvert #11 pour tracer la question.
- Vérification : `javac src/*.java` compile, `java Panier` affiche 18.6.

## Ce qui a coincé

- Le Bloc-notes a ajouté des `\` devant les `##` et les `-` de journal.md. Mon binôme l'a relevé en revue sur la PR #8 et je l'ai corrigé (de07484).
- Mes PR #8 et #12 modifiaient toutes les deux journal.md : après la fusion de #8, la #12 était en conflit. Je l'ai résolu en fusionnant main dans ma branche (2170691).
- Pas de réponse du commanditaire sur le taux de TVA avant de devoir trancher.

## Ce que je referais autrement

- Poser la question métier au commanditaire dès le début du J3.
- Fusionner main dans mes branches plus souvent, ou éviter que deux PR ouvertes touchent le même fichier.
- Écrire le Markdown dans IntelliJ plutôt que dans le Bloc-notes.
- Prendre une part du J1 avec mon binôme.