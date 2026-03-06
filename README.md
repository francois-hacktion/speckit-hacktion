# Speckit Hacktion

Fork personnalisé de [Specify](https://github.com/specify-dev/specify) avec un workflow optimisé pour Claude Code et les sub-agents.

## Différences avec Specify upstream

| Aspect | Specify | Speckit Hacktion |
|--------|---------|-----------------|
| Planification | Séquentielle, manuelle | Auto-lancée après validation spec (plan → tasks → analyze) |
| Agent Review | Absent | Sub-agent bloquant après chaque US, auto-correction CRITICAL/HIGH |
| Agent Merge | Absent | PR + merge automatiques par feature |
| Parallélisme | Non prévu | Entre features (worktree isolé par feature) |
| Sub-agents | Non utilisés | Par US (isolation contexte) + Agent Reviewer + Agent Merge |
| Constitution | Template basique | Template enrichi avec section Agent Review Rules |

## Utilisation

### Nouveau projet

```bash
gh repo create mon-projet --template hacktion/speckit-hacktion --private --clone
cd mon-projet
```

### Workflow

```
/speckit.constitution          # Définir les principes du projet
/speckit.specify [feature]     # Créer la spec → validation utilisateur
                               # → auto: plan → tasks → analyze
/speckit.implement             # Exécution par US avec Agent Review + Merge
```

### Architecture du workflow

```
Fondation (séquentiel, validation humaine) :
  constitution → specify → validation

Exécution (automatique, parallèle entre features) :
  Feature A (worktree) : plan → tasks → analyze → implement
  Feature B (worktree) : plan → tasks → analyze → implement

Implement (séquentiel au sein d'une feature) :
  Groupe 0 (setup) → US1 (sub-agent → Agent Review) → US2 → ... → PR → Agent Merge
```

## Structure

```
.claude/commands/          # Commandes slash Speckit
  speckit.analyze.md       # Analyse cross-artifacts + Agent Reviewer
  speckit.checklist.md     # Génération de checklists
  speckit.clarify.md       # Clarification de specs
  speckit.constitution.md  # Création/MAJ constitution projet
  speckit.implement.md     # Implémentation par US avec sub-agents
  speckit.plan.md          # Planification technique
  speckit.specify.md       # Spécification fonctionnelle
  speckit.tasks.md         # Découpage en tâches
  speckit.taskstoissues.md # Conversion tâches → GitHub Issues
.specify/
  templates/               # Templates pour les artifacts
  scripts/bash/            # Scripts utilitaires (branches, prérequis)
  memory/                  # Constitution projet (vide dans le template)
```

## Configuration projet

Après initialisation, ajouter dans le `CLAUDE.md` du projet :

```markdown
## Autorisations Speckit (override des règles globales)
- **Agent Merge** : dans le cadre de `/speckit.implement`, Claude est autorisé à
  `gh pr create` et `gh pr merge` sans confirmation manuelle.
- **Agent Reviewer** : dans le cadre de `/speckit.analyze`, le sub-agent est autorisé
  à modifier `plan.md`, `tasks.md`, `data-model.md` pour corriger les issues
  CRITICAL/HIGH. Jamais `spec.md`.
```

## Maintenance

Après chaque projet, reviewer les ajustements fondamentaux et les remonter dans ce repo template :

```bash
# Depuis le projet
cd /chemin/vers/projet
git diff main -- .claude/commands/speckit.*.md .specify/templates/

# Comparer avec le template
diff -r .claude/commands/ /chemin/vers/speckit-hacktion/.claude/commands/

# Si des améliorations génériques sont identifiées → PR sur ce repo
```

## Licence

MIT
