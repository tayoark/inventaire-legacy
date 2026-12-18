# REX : Tayo

## Ce que j'ai fait

- Audit et premiers nettoyages directement sur `main`, avant le partage du dépôt : audit et journal (`d27ca5d`), `.gitignore` et `.env.example` (`7f2046a`), retrait du binaire et de la copie `.bak` (`c5d8da7`), LICENSE, README et CONTRIBUTING (`1f0b791`), unification des identités de Marc Durand avec `.mailmap` (`98f4f5e`), `.DS_Store` ignoré (`606365e`).
- PR #9 : modèle de PR et CODEOWNERS (`76e58f1`), étape facultative 14, sans issue dédiée.
- PR #15 : CHANGELOG de la v1.0.0 (`f1a4a8c`), reformulé après revue (`9220141`), issue #3.
- Revues faites sur les PR de mon binôme : #7, #8, #12, puis #13 (son REX).

## Preuves

- Revue reçue sur #9 : mon binôme a relevé que `* @tayoark` seul me demanderait en revue sur mes propres PR, que je ne peux pas approuver. Corrigé dans `4cbfee8` (`* @tayoark @mylordfelix`).
- Revue reçue sur #15 : il a demandé de remplacer « conflit entre arrondi et nouvelle-tva », qui ne veut rien dire pour un client, par l'effet réel : total TTC arrondi au centime, TVA à 20 % en attendant la confirmation du commanditaire (#11). Corrigé dans `9220141`.
- Revue donnée sur #13 : j'ai vérifié ses numéros de PR et d'issues et ses hashes (`2170691`, `de07484`) avec `git cat-file -t`. J'ai suggéré de citer le hash du commit « taux » (`6fbff92`), que j'ai retrouvé avec `git log --all --oneline | grep -i taux`.
- Revue donnée sur #12 : [recopiez ici un commentaire réel de vos résultats, avec le fichier et la ligne].
- Conflit arrondi / nouvelle-tva : résolu par mon binôme (`3af0c0c`, fusion `2170691`) en gardant l'arrondi au centime et le taux de 20 %. J'ai relu la PR #12 avant fusion.
- [SUPPRIMER SI JE NE L'AI PAS FAIT] Secret retiré de tout l'historique : `git log --all -- .env` ne renvoie rien.

## Ce qui a coincé

- J'ai collé le contenu du changelog directement dans le terminal au lieu de l'écrire dans un fichier : les accents graves ont ouvert un `quote>` bloquant. Solution : Ctrl+C, puis un heredoc entre quotes (`<<'EOF'`).
- `git pull` sur `main` échouait faute de branche amont. Réglé avec `git branch --set-upstream-to=origin/main main`.
- J'ai créé l'issue #14 en doublon de #3 sans avoir listé les issues existantes. Je l'ai fermée comme doublon.
- J'avais écrit « Ferme #3 » dans une PR : GitHub ne reconnaît que les mots-clés anglais (`Closes`), donc l'issue ne se serait pas fermée toute seule. Corrigé avant la fusion.

## Ce que je ferais autrement

- Lister les issues existantes (`gh issue list`) avant d'en ouvrir une nouvelle.
- Écrire mes fichiers dans un éditeur plutôt qu'en collant dans le terminal.
- Rédiger le changelog en pensant au client dès le départ : l'effet des changements, pas les noms de branches.
- Ouvrir une issue pour l'étape facultative 14 également, pour que chaque PR soit reliée à une issue.
