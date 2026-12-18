# Audit de inventaire-legacy

## 1. Secret commité
- Où : `.env` (PAIEMENT_API_KEY), ajouté au commit « fix » de m.durand
- Pourquoi : une clé d'API dans l'historique reste lisible par quiconque clone le dépôt, même si le fichier est supprimé plus tard.
- Ce que je ferai : le retirer de tout l'historique avec `git filter-repo` avant toute publication, ajouter `.env` au `.gitignore` et versionner un `.env.example` sans valeur.

## 2. Fichier compilé versionné
- Où : `target/Panier.class`, commit « fix 2 »
- Pourquoi : un binaire se régénère à partir des sources ; le versionner alourdit le dépôt, crée des conflits inutiles et peut ne pas correspondre au code.
- Ce que je ferai : le retirer du dépôt (`git rm`) et ignorer `target/` et `*.class`.

## 3. Copie de sauvegarde dans les sources
- Où : `src/Panier.java.bak`
- Pourquoi : c'est un doublon de `Panier.java` qui peut diverger et prête à confusion ; Git garde déjà l'historique des versions.
- Ce que je ferai : le supprimer et ignorer `*.bak`.

## 4. Notes de travail à la racine
- Où : `notes.txt` (« à faire : README, tests, version 1.0 »)
- Pourquoi : une liste de tâches dans un fichier n'est ni suivie ni assignée ; elle appartient aux issues.
- Ce que je ferai : en reprendre le contenu dans les issues du milestone v1.0.0, puis retirer le fichier si le commanditaire est d'accord.

## 5. Fichier inexpliqué
- Où : `.depot` (racine)
- Pourquoi : personne ne sait à quoi il sert, et un fichier sans rôle connu est un risque ou du bruit.
- Ce que je ferai : demander au commanditaire avant de décider de le documenter ou de le retirer.

## 6. Messages de commit illisibles
- Où : init, modifs, fix, fix 2, final, final VRAI, wip, taux, ça marche ???
- Pourquoi : on ne comprend ni ce qui a changé ni pourquoi, ce qui rend l'historique inutilisable pour un changelog ou un retour en arrière.
- Ce que je ferai : fixer un format dans CONTRIBUTING.md (`type: résumé`), l'appliquer à tout nouveau commit et utiliser des squash merges avec des messages clairs. Je ne réécris pas les anciens messages.

## 7. Même développeur sous deux identités
- Où : `Marc Durand <marc.durand@perso.example>` et `m.durand <m.durand@ecole.example>`
- Pourquoi : `git shortlog` compte deux personnes, ce qui fausse les statistiques et l'attribution.
- Ce que je ferai : ajouter un `.mailmap` et le vérifier avec `git shortlog -sne`.

## 8. Branche abandonnée
- Où : `test-marc` (commit « wip » : un commentaire `// essai`)
- Pourquoi : une branche morte encombre le dépôt et laisse croire qu'un travail est en cours.
- Ce que je ferai : vérifier avec `git log main..test-marc` qu'elle ne porte rien d'utile, puis la supprimer en local et sur GitHub.

## 9. Deux branches modifient la même ligne
- Où : `arrondi` et `nouvelle-tva`, `src/Panier.java`, méthode `totalTtc`
- Pourquoi : les deux remplacent la même ligne de calcul ; la seconde fusion produira un conflit qu'il faut trancher.
- Ce que je ferai : demander au commanditaire quel taux de TVA s'applique et si l'arrondi au centime est voulu, écrire ma prédiction avant de fusionner, puis résoudre le conflit par Pull Request en justifiant le choix.

## 10. Fichiers de base absents
- Où : pas de README, CONTRIBUTING, LICENSE ni `.gitignore` ; pas de tests ; pas de version publiée
- Pourquoi : sans eux, personne ne sait comment compiler, contribuer ou réutiliser le projet, ni quelle version est livrée.
- Ce que je ferai : ajouter README, CONTRIBUTING, LICENSE et `.gitignore`, noter l'absence de tests, et publier la v1.0.0 sur un tag annoté avec changelog.

## Si le dépôt avait déjà été public
- Considérer la clé comme compromise : la révoquer et en générer une nouvelle chez le fournisseur de paiement.
- Vérifier dans ses journaux d'utilisation si elle a servi.
- Ne pas se contenter de réécrire l'historique : des clones, des forks et des caches peuvent en garder une copie.
- Stocker la nouvelle clé hors du dépôt (variable d'environnement) et activer la détection de secrets de GitHub.
