# Pratique — Messages de commit professionnels

## 1. Vérifier les modifications

```bash
git status
git diff
```

- Identifier les fichiers modifiés.
- Vérifier les lignes ajoutées (+) et supprimées (-).
- S'assurer qu'aucune donnée sensible n'est présente.

## 2. Préparer et créer un commit

```bash
git add index.php
git diff --staged
git commit -m "feat: ajout d'une fonctionnalité"
```

## 3. Vérifier le résultat

```bash
git status
```

Résultat attendu :

```text
nothing to commit, working tree clean
```

## 4. Objectif atteint

- Vérifier les modifications avant chaque commit.
- Ne jamais enregistrer de données sensibles.
- Utiliser des messages courts et professionnels (`feat:`, `fix:`, `docs:`).
- Créer des commits atomiques.