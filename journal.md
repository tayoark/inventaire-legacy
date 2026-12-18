# Journal TP 06

## Étape 1 - Hash du premier commit

07e4b84cdd37fd3d99976c413fb6e90635c5ea16

## Branche morte test-marc (issue #6)

- git log main..test-marc : un seul commit, 70ae36f « wip ».
- Son contenu : une ligne `// essai` ajoutée à la fin de Stock.java, sans aucun effet sur le code.
- Conclusion : rien à récupérer, la branche peut être supprimée en local et sur GitHub.

## J3 – Prédiction avant la fusion (16hXX)

- Je pense voir un conflit dans src/Panier.java, sur la ligne `return …` de totalTtc() : arrondi ajoute un arrondi au centime, nouvelle-tva change le taux de 1.20 à 1.055.
- À mon avis, il faut garder l'arrondi (correction technique) et appliquer le taux confirmé par le commanditaire. 16h48

## J3 – Ce que j'ai vu
 CONFLICT (content): Merge conflict in src/Panier.java
    <<<<<<< HEAD
            return Math.round(total * 1.20 * 100) / 100.0;
    =======
            return total * 1.055;
    >>>>>>> origin/nouvelle-tva

- Prédiction confirmée : conflit sur la ligne return de totalTtc().
- Résolution : je garde l'arrondi au centime et le taux de 20 %. Le passage à 5,5 % n'est justifié nulle part. La confirmation du taux est demandée au commanditaire dans #11.
- Vérification : javac compile, java Panier affiche 18.6.