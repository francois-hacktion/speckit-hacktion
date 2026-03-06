# Speckit Hacktion

**Un kit de pilotage de projets logiciels par l'IA, pensé pour ceux qui ne codent pas.**

---

## Pourquoi ce projet existe

Je suis François Pannecoucke, consultant en transformation digitale. Je ne suis pas développeur. Mais je construis des applications — avec l'aide de Claude Code, l'assistant IA d'Anthropic.

En travaillant sur mes projets, j'ai constaté un problème récurrent : l'IA est excellente pour écrire du code, mais elle a besoin d'un cadre rigoureux pour produire un résultat fiable. Sans méthode, on obtient du code qui "marche" mais qu'on ne maîtrise pas. Avec une bonne méthode, on obtient un logiciel qu'on comprend, qu'on contrôle, et qu'on peut faire évoluer.

**Speckit Hacktion** est cette méthode. C'est un ensemble de commandes et de templates qui transforment Claude Code en véritable équipe de développement autonome — avec des rôles clairs, des points de contrôle, et un humain qui reste aux commandes des décisions importantes.

Ce repo est public parce que je crois que ce type d'outil doit être partagé. Si vous êtes dans la même situation que moi — capable de penser un produit mais pas de le coder seul — ce projet est pour vous.

---

## Ce que fait Speckit Hacktion

### Le principe

Vous décrivez ce que vous voulez en langage naturel. L'IA s'occupe du reste : planification technique, découpage en tâches, implémentation, revue de qualité, et livraison. Vous n'intervenez qu'aux moments qui comptent.

### Le workflow en 3 temps

**1. Vous décidez** — L'IA n'agit pas sans votre accord sur les choix structurants.

Vous définissez les principes de votre projet (la "constitution"), puis vous décrivez chaque fonctionnalité en quelques phrases. L'IA produit une spécification complète que vous validez avant toute ligne de code.

**2. L'IA planifie** — Automatiquement, sans intervention.

Dès que vous validez une spec, l'IA enchaîne la planification technique, le découpage en tâches, et une analyse de cohérence. Si elle détecte des problèmes critiques, elle les corrige elle-même. Si elle ne peut pas, elle vous alerte avec une explication claire.

**3. L'IA construit et se relit** — Avec des garde-fous intégrés.

Chaque fonctionnalité est implémentée étape par étape. Après chaque bloc de travail, un "Agent Review" — un second regard IA indépendant — vérifie la sécurité, la qualité et la conformité. Rien n'est livré sans cette validation. Si la review échoue deux fois, l'IA s'arrête et vous explique le problème.

### Ce qui le distingue

| Aspect | Approche classique | Avec Speckit Hacktion |
|--------|-------------------|----------------------|
| Qui planifie ? | Vous, manuellement | L'IA, après votre validation |
| Qui vérifie la qualité ? | Personne (ou vous, sans expertise) | Un Agent Review automatique et systématique |
| Qui livre ? | Vous devez comprendre git, les PR, le merge | L'IA gère tout, vous vérifiez le résultat |
| Plusieurs fonctionnalités en parallèle ? | Trop complexe à gérer seul | Chaque feature avance dans son espace isolé |
| Quand intervenez-vous ? | En permanence | Aux 2 moments clés : validation de la spec et résolution de blocages |

---

## Comment l'utiliser

### Prérequis

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installé et configuré
- Un compte GitHub
- C'est tout. Pas besoin de savoir coder.

### Démarrer un nouveau projet

```bash
gh repo create mon-projet --template francois-hacktion/speckit-hacktion --private --clone
cd mon-projet
```

### Les commandes essentielles

Toutes les commandes se lancent dans Claude Code avec un `/` :

| Commande | Ce qu'elle fait |
|----------|----------------|
| `/speckit.constitution` | Poser les fondations du projet (principes, contraintes, stack technique) |
| `/speckit.specify` | Décrire une fonctionnalité → l'IA produit la spec complète |
| `/speckit.implement` | Lancer la construction → l'IA code, vérifie et livre |

Les commandes intermédiaires (`plan`, `tasks`, `analyze`) sont lancées automatiquement. Vous n'avez pas besoin de les appeler vous-même.

### Après la mise en route

Ajoutez ce bloc dans le fichier `CLAUDE.md` de votre projet pour autoriser l'IA à livrer de manière autonome :

```markdown
## Autorisations Speckit
- **Agent Merge** : Claude est autorisé à créer et merger les Pull Requests
  dans le cadre de /speckit.implement.
- **Agent Reviewer** : Claude est autorisé à corriger les artifacts techniques
  (plan, tâches, modèle de données) s'il détecte des incohérences critiques.
  Il ne modifie jamais la spécification fonctionnelle validée par l'utilisateur.
```

---

## Origine et filiation

Ce projet est un fork personnalisé de [Specify](https://github.com/specify-dev/specify), un excellent framework de Spec-Driven Development. Speckit Hacktion y ajoute une couche d'automatisation et d'autonomie adaptée à un usage avec Claude Code et ses sub-agents.

Les ajouts principaux par rapport à Specify :
- **Planification automatique** après validation de la spec
- **Agent Review** : un second regard IA qui valide systématiquement la qualité
- **Agent Merge** : livraison automatique sans intervention manuelle
- **Parallélisme entre features** : chaque fonctionnalité avance dans son espace isolé
- **Constitution pilotable** : les règles de review sont définies par projet, pas hardcodées
- **Commande de synchronisation** : pour maintenir le template à jour après chaque projet

---

## Comment ce repo évolue

Ce template est un outil vivant. Après chaque projet, je fais une revue pour identifier ce qui a bien fonctionné et ce qui peut être amélioré. Les ajustements génériques remontent ici. Les règles spécifiques à un projet restent dans le projet.

La commande `/speckit.sync-template` automatise cette revue : elle compare les commandes du projet courant avec ce template et identifie les améliorations à remonter.

Si vous utilisez ce template et trouvez des améliorations, les contributions sont les bienvenues.

---

## Structure du repo

```
.claude/commands/        Commandes slash (le coeur du workflow)
.specify/templates/      Templates pour les documents générés
.specify/scripts/        Scripts utilitaires
```

Pas de code applicatif ici — uniquement des instructions et des templates. Ce repo est le moule, pas le gâteau.

---

## Licence

MIT — Utilisez-le, modifiez-le, partagez-le librement.

---

*Construit avec [Claude Code](https://docs.anthropic.com/en/docs/claude-code) par [François Pannecoucke / Hacktion](https://github.com/francois-hacktion)*
