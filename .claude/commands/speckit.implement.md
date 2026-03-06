---
description: Execute the implementation plan by processing and executing all tasks defined in tasks.md
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

1. Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` from repo root and parse FEATURE_DIR and AVAILABLE_DOCS list. All paths must be absolute.

2. **Check checklists status** (if FEATURE_DIR/checklists/ exists):
   - Compter items complets / incomplets par fichier checklist
   - Si incomplet : afficher le tableau et demander confirmation avant de continuer
   - Si tout complet : continuer automatiquement

3. Load and analyze the implementation context:
   - **REQUIRED**: Read tasks.md pour la liste des taches et le plan d'execution
   - **REQUIRED**: Read plan.md pour la stack, l'architecture, et la structure de fichiers
   - **IF EXISTS**: Read data-model.md, contracts/, research.md, quickstart.md

4. **Project Setup Verification**:
   - Verifier / creer les fichiers d'ignore selon le projet detecte (`.gitignore`, `.dockerignore`, etc.)

5. **Parse tasks.md et grouper par User Story** :
   - Extraire toutes les tâches avec ID, description, chemins, marqueurs `[P]` et labels `[USn]`
   - **Groupe 0 — Setup & Foundational** : tâches sans label `[USn]` (Phase 1 + Phase 2) — exécutées en premier, séquentiellement
   - **Groupe US1, US2, US3...** : un groupe par User Story — exécutées séquentiellement (US1 puis US2 puis US3)

6. **GitHub Issues Setup** :
   - Vérifier si les Issues GitHub existent déjà pour cette feature (chercher par titre correspondant aux task IDs)
   - Si non : exécuter le workflow `/speckit.taskstoissues` — crée une Issue par tâche, labelisée par US
   - Construire le mapping `{ "T001": 12, "T002": 13, ... }` (Task ID → Issue Number GitHub)
   - Ce mapping est utilisé dans tous les commits : `feat: [T001] description — Closes #12`
   - Si pas de remote GitHub : passer cette étape, commits sans `Closes #N`

7. **Exécution du Groupe 0 — Setup & Foundational** (séquentiel, branche feature) :
   - Exécuter Phase 1 puis Phase 2 séquentiellement
   - Commit après chaque groupe logique : `chore: [T00X] description`
   - Marquer chaque tâche complétée `[X]` dans tasks.md
   - **Checkpoint** : confirmer que Phase 1 + Phase 2 sont complètes avant de lancer les US

8. **Exécution des User Stories** (séquentielles, chacune déléguée à un sub-agent) :

   Pour chaque US dans l'ordre (US1, puis US2, puis US3...), lancer un sub-agent dédié :

   **Pourquoi un sub-agent par US** : isolation de contexte. Chaque sub-agent reçoit uniquement le contexte pertinent pour son US, ce qui évite la saturation de la fenêtre de contexte sur les grosses features.

   **Prompt de chaque sub-agent US** :
   - Liste ordonnée des tâches de cette US
   - Mapping Task ID → Issue Number
   - Contexte d'implémentation (plan.md, contracts/, research.md)
   - Format de commit obligatoire : `feat: [T0XX] description — Closes #N`
   - Marquer chaque tâche `[X]` dans tasks.md après complétion
   - Exécuter les tâches strictement en ordre — ne jamais sauter une tâche
   - Les tâches `[P]` peuvent être exécutées en parallèle si elles portent sur des fichiers distincts
   - En cas d'échec sur une tâche : stopper et reporter avec contexte d'erreur

   **Agent Review** (sub-agent bloquant, après complétion de chaque US) :

   Lire les règles Agent Review depuis `constitution.md` (section "Agent Review Rules" ou section VII).
   Appliquer toutes les règles bloquantes et warnings définis par le projet.

   Si aucune section Agent Review n'existe dans la constitution, appliquer ces règles universelles :

   *Règles bloquantes — FAIL = correction obligatoire :*
   - Sécurité : aucun secret hardcodé ; pas de comparaison naïve de secrets (utiliser timing-safe)
   - Qualité : type-checker sans erreur ; linting propre
   - Tests : tous les tests passent
   - Conformité spec : l'implémentation correspond aux acceptance criteria de la spec pour cette US

   *Warnings non bloquants (signaler uniquement) :*
   - README.md non mis à jour alors qu'une nouvelle commande de déploiement a été ajoutée
   - Fichier d'exemple de variables d'environnement absent alors qu'une nouvelle variable a été introduite

   Si FAIL : corriger, recommiter, relancer l'Agent Review (max 2 tentatives).
   Si toujours FAIL après 2 tentatives : stopper, reporter à l'utilisateur avec liste précise des points bloquants.

   **Passage à l'US suivante** : uniquement après Agent Review PASS de l'US courante.

9. **PR & Agent Merge** (après complétion de toutes les US) :

   Créer une PR unique pour la feature entière :
   ```bash
   gh pr create \
     --base "main" \
     --head "${FEATURE_BRANCH}" \
     --title "feat: ${feature_title}" \
     --body "${pr_summary}"

   gh pr merge "${FEATURE_BRANCH}" --squash --delete-branch
   ```

   Contenu du PR body (non technique, lisible par l'utilisateur) :
   - Ce que cette feature apporte fonctionnellement (résumé par US)
   - Liste des fichiers créés ou modifiés
   - Commande quickstart.md pour tester si applicable
   - Issues GitHub fermées par cette PR

10. **Validation finale** :
    - Vérifier que tous les GitHub Issues de la feature sont fermés
    - Confirmer que tasks.md ne contient plus de `[ ]`
    - Produire un résumé : US complétées, Issues fermées, points d'attention éventuels

Note: Ce workflow suppose que `/speckit.tasks` + `/speckit.analyze` (avec Agent Reviewer PASS) ont été exécutés. Si tasks.md est incomplet, relancer `/speckit.tasks` d'abord.

**Parallélisme** : ce workflow est séquentiel au sein d'une feature. Le parallélisme s'obtient en lançant `/speckit.implement` sur **plusieurs features simultanément**, chacune dans son propre worktree isolé (créé par `/speckit.specify`).
