# [PROJECT_NAME] Constitution
<!-- Example: Spec Constitution, TaskFlow Constitution, etc. -->

## Core Principles

### [PRINCIPLE_1_NAME]
<!-- Example: I. Library-First -->
[PRINCIPLE_1_DESCRIPTION]
<!-- Example: Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries -->

### [PRINCIPLE_2_NAME]
<!-- Example: II. CLI Interface -->
[PRINCIPLE_2_DESCRIPTION]
<!-- Example: Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats -->

### [PRINCIPLE_3_NAME]
<!-- Example: III. Test-First (NON-NEGOTIABLE) -->
[PRINCIPLE_3_DESCRIPTION]
<!-- Example: TDD mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced -->

### [PRINCIPLE_4_NAME]
<!-- Example: IV. Integration Testing -->
[PRINCIPLE_4_DESCRIPTION]
<!-- Example: Focus areas requiring integration tests: New library contract tests, Contract changes, Inter-service communication, Shared schemas -->

### [PRINCIPLE_5_NAME]
<!-- Example: V. Observability, VI. Versioning & Breaking Changes, VII. Simplicity -->
[PRINCIPLE_5_DESCRIPTION]
<!-- Example: Text I/O ensures debuggability; Structured logging required; Or: MAJOR.MINOR.BUILD format; Or: Start simple, YAGNI principles -->

## [SECTION_2_NAME]
<!-- Example: Stack & Intégrations Externes, Security Requirements, Performance Standards, etc. -->

[SECTION_2_CONTENT]
<!-- Example: Technology stack requirements, compliance standards, deployment policies, etc. -->

## Workflow Git & Livraison Continue

<!-- Section lue par /speckit.implement et /speckit.analyze pour piloter le workflow automatisé.
     Adaptez les règles ci-dessous à votre projet. -->

- Chaque **feature** DOIT être développée dans un worktree isolé (une branche par feature).
- Les **User Stories** au sein d'une feature sont exécutées **séquentiellement** — chacune déléguée à un sub-agent pour l'isolation de contexte.
- Les commits DOIVENT référencer les GitHub Issues (`Closes #N`).
- Un **Agent Review bloquant** DOIT valider après chaque US (voir règles ci-dessous).
- Une **PR unique par feature** est créée et mergée par Claude (Agent Merge) sans intervention manuelle.
- Le **parallélisme** s'applique entre features distinctes.
- L'utilisateur intervient uniquement si l'Agent Review échoue après deux tentatives de correction.

### Agent Review Rules

#### Blocking (FAIL = correction obligatoire avant PR)
<!-- Adaptez ces règles à votre stack et vos contraintes métier -->
- Sécurité : aucun secret hardcodé ; comparaison de secrets en timing-safe
- Qualité : type-checker sans erreur ; linting propre
- Tests : tous les tests passent
- Conformité spec : l'implémentation correspond aux acceptance criteria de la spec
- [PROJECT_SPECIFIC_BLOCKING_RULE_1]
<!-- Example: Workers : ArrayBuffer natif partout, jamais Buffer Node.js -->
- [PROJECT_SPECIFIC_BLOCKING_RULE_2]
<!-- Example: L'IA n'accède pas aux IDs financiers ; actions externes protégées par validation humaine -->

#### Warnings (signaler uniquement)
- README.md non mis à jour si nouvelle commande de déploiement ajoutée
- Fichier d'exemple de variables d'environnement absent si nouvelle variable introduite
- [PROJECT_SPECIFIC_WARNING_1]
<!-- Example: Documentation API non mise à jour après modification d'endpoint -->

## [SECTION_3_NAME]
<!-- Example: Additional Constraints, Performance Standards, etc. -->

[SECTION_3_CONTENT]
<!-- Example: Additional project-specific constraints -->

## Governance
<!-- Example: Constitution supersedes all other practices; Amendments require documentation, approval, migration plan -->

[GOVERNANCE_RULES]
<!-- Example: All PRs/reviews must verify compliance; Complexity must be justified; Use [GUIDANCE_FILE] for runtime development guidance -->

**Version**: [CONSTITUTION_VERSION] | **Ratified**: [RATIFICATION_DATE] | **Last Amended**: [LAST_AMENDED_DATE]
<!-- Example: Version: 2.1.1 | Ratified: 2025-06-13 | Last Amended: 2025-07-16 -->
