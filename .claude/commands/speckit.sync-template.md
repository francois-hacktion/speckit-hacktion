---
description: Comparer les commandes Speckit du projet courant avec le repo template et proposer un alignement bidirectionnel.
---

## User Input

```text
$ARGUMENTS
```

## Objectif

Identifier les divergences entre les commandes Speckit du **projet courant** et le **repo template** (`speckit-hacktion`), puis proposer un plan d'alignement.

## Outline

1. **Localiser le template** :
   - Chercher le repo template dans `~/Claude-Projets/speckit-hacktion/`
   - Si absent : demander le chemin à l'utilisateur

2. **Comparer les fichiers** :
   - Pour chaque `.claude/commands/speckit.*.md` : diff entre projet et template
   - Pour chaque `.specify/templates/*.md` : diff entre projet et template
   - Ignorer `.specify/memory/constitution.md` (toujours projet-spécifique)

3. **Classifier les divergences** :

   **Améliorations génériques** (candidats pour remonter au template) :
   - Corrections de bugs dans le workflow
   - Nouvelles étapes de validation
   - Meilleure gestion d'erreur
   - Optimisations de prompts

   **Ajustements projet-spécifiques** (à ne PAS remonter) :
   - Références à des noms, services, IDs spécifiques au projet
   - Règles métier hardcodées
   - Chemins de fichiers propres au projet

4. **Produire le rapport** :

   ```markdown
   ## Speckit Sync Report — [DATE]

   ### Projet → Template (améliorations à remonter)
   | Fichier | Changement | Type |
   |---------|-----------|------|
   | speckit.implement.md | Ajout gestion retry sur gh pr merge | Générique |

   ### Template → Projet (mises à jour du template non appliquées)
   | Fichier | Changement | Type |
   |---------|-----------|------|
   | speckit.analyze.md | Nouvelle heuristique severity | Générique |

   ### Divergences projet-spécifiques (pas de sync)
   | Fichier | Raison |
   |---------|--------|
   ```

5. **Sur validation de l'utilisateur** :
   - Appliquer les mises à jour Template → Projet
   - Préparer un commit dans le repo template pour les améliorations Projet → Template
   - Ne jamais modifier automatiquement le template sans validation explicite

## Principes

- Le template est la **source de vérité** pour le workflow générique
- La constitution du projet est la **source de vérité** pour les règles métier
- Les commandes du projet peuvent diverger du template si c'est justifié par la constitution
- Toute amélioration générique DOIT remonter au template pour bénéficier aux futurs projets
