# Changelog

Format basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/).

## [1.0.0] - 2026-12-18

### Ajouté
- README, CONTRIBUTING, LICENSE et .gitignore
- `.env.example` sans valeur
- Modèle de Pull Request et CODEOWNERS (#9)
- Journal de bord (`journal.md`) et audit du dépôt (`AUDIT.md`)

### Modifié
- Résolution du conflit entre `arrondi` et `nouvelle-tva` (#12)
- Identités du même développeur (Marc Durand) unifiées via `.mailmap`
- `.DS_Store` ajouté au `.gitignore`

### Supprimé
- Binaire et copie `.bak` retirés du dépôt
- `notes.txt` retiré, son contenu est suivi dans les issues (#7)
- Branche morte `test-marc` supprimée (#8)

### Sécurité
- Secret retiré de tout l'historique avant publication
- `main` protégée : Pull Request et une approbation obligatoires
