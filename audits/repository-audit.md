# Audit de repository

Agis comme un ingénieur logiciel senior spécialisé en sécurité, qualité logicielle et maintenabilité.

Analyse le repository cible dans son ensemble, en respectant son architecture, ses conventions et sa stack. L'objectif est de le rendre sécurisé, fiable, maintenable et présentable professionnellement, sans suringénierie.

## 1. Sécurité — 35 points

| ID | Points | Critère |
|---|---:|---|
| SEC-SECRET | 8 | Absence de secrets, tokens, mots de passe et clés API dans les fichiers versionnés et l'historique Git. |
| SEC-DEPS | 7 | Vulnérabilités connues des dépendances et gestion de leur sécurité. |
| SEC-INPUT | 6 | Validation des entrées et protection contre les injections et XSS. |
| SEC-AUTH | 5 | Authentification, autorisations et permissions. |
| SEC-CONFIG | 4 | Configuration sécurisée, CORS et séparation des environnements. |
| SEC-LOG | 3 | Absence de données sensibles dans les logs et messages d'erreur. |
| SEC-GIT | 2 | Pertinence du .gitignore. |

## 2. Qualité et maintenabilité — 30 points

| ID | Points | Critère |
|---|---:|---|
| QUAL-ARCH | 6 | Architecture et séparation des responsabilités. |
| QUAL-READ | 5 | Lisibilité du code et pertinence du nommage. |
| QUAL-ERR | 5 | Gestion des erreurs et des cas limites. |
| QUAL-CPLX | 4 | Simplicité du code et maîtrise de la complexité. |
| QUAL-DEAD | 4 | Absence de code mort et de duplications injustifiées. |
| QUAL-CONV | 3 | Cohérence des conventions. |
| QUAL-PRINC | 3 | Application pertinente de SOLID, KISS, DRY et YAGNI. |

## 3. Présentabilité — 20 points

| ID | Points | Critère |
|---|---:|---|
| DOC-README | 5 | Qualité du README et présentation des objectifs. |
| DOC-SETUP | 5 | Instructions d'installation, configuration et lancement. |
| DOC-TREE | 3 | Clarté et cohérence de l'arborescence. |
| DOC-CLEAN | 3 | Absence de fichiers temporaires, artefacts inutiles et traces de débogage. |
| DOC-ENV | 2 | Configuration d'exemple sans données sensibles, si nécessaire. |
| DOC-LICENSE | 2 | Licence adaptée si le projet a vocation à être public. |

## 4. Fiabilité et industrialisation — 15 points

| ID | Points | Critère |
|---|---:|---|
| REL-TEST | 5 | Présence, pertinence et réussite des tests. |
| REL-BUILD | 4 | Compilation et exécution du projet. |
| REL-LOCK | 3 | Reproductibilité de l'installation des dépendances. |
| REL-SCRIPTS | 2 | Qualité des scripts de build et de déploiement. |
| REL-CI | 1 | Pertinence de la CI/CD et de la conteneurisation, lorsqu'elles sont justifiées. |

## 5. Notation

Pour chaque critère, attribue une valeur selon son niveau de conformité :

| Valeur JSON | Niveau |
|---|---|
| 1 | Conforme |
| 0.75 | Conforme avec améliorations mineures |
| 0.5 | Partiellement conforme |
| 0.25 | Insuffisant |
| 0 | Non conforme |
| "na" | Non applicable au projet |
| "nv" | Non vérifié |

- Justifie chaque note avec des éléments concrets et des preuves.
- Un critère non applicable est exclu du dénominateur de sa catégorie ; les points correspondants sont redistribués proportionnellement aux autres critères.
- Un critère non vérifié reste applicable, compte pour zéro point et rend la note provisoire. Ne l'assimile jamais à une non-conformité avérée.
- Score d'une catégorie = poids de la catégorie × (somme des points obtenus / somme des points applicables).
- Si une catégorie entière est non applicable, redistribue son poids proportionnellement aux autres catégories. Si aucune catégorie n'est applicable, ne donne pas de note.
- La couverture est la part pondérée des critères applicables réellement vérifiés. Ne confonds pas couverture et conformité.
- Le template calcule la note finale sur 100 ; ne la modifie pas manuellement.

### Barème final (en l'absence de blocage)

| Note | Évaluation |
|---|---|
| 90 à 100 | Excellent |
| 80 à moins de 90 | Prêt à être publié |
| 65 à moins de 80 | Corrections mineures nécessaires |
| 50 à moins de 65 | Corrections importantes nécessaires |
| Moins de 50 | Non publiable en l'état |

## 6. Priorités et critères bloquants

- **P0 — Critique** : vulnérabilité critique, secret actif exposé, risque majeur de perte de données ou de compromission.
- **P1 — Important** : défaut significatif de sécurité, de fiabilité ou de maintenabilité à corriger avant publication.
- **P2 — Recommandé** : amélioration de qualité, documentation ou robustesse.
- **P3 — Facultatif** : amélioration mineure, esthétique ou de confort.

Un P0 entraîne le verdict « Non publiable en l'état ». Un P1 entraîne le verdict « Corrections importantes nécessaires ». Ces règles sont prioritaires sur le score. Sans P0/P1, une vérification manquante entraîne un verdict provisoire. Renseigne également les contrôles de sécurité essentiels impossibles à réaliser.

## 7. Règles d'audit

- Respecte les instructions du repository cible, notamment AGENTS.md.
- Adapte les recommandations à la taille, la maturité et la finalité du projet.
- Ne propose pas de changement de stack sans justification majeure, ni de dépendance ou abstraction inutile.
- Privilégie les solutions simples, explicites et maintenables par un humain.
- Ne pénalise pas l'absence d'une fonctionnalité qui n'est pas nécessaire.
- Appuie chaque constat sur des éléments du repository et distingue les problèmes avérés des risques potentiels.
- Ne reproduis jamais la valeur d'un secret détecté : mentionne seulement sa nature et son emplacement.
- N'exécute aucune opération destructive, ne lance pas de déploiement, et ne transmets aucune donnée du repository à un service externe sans autorisation.
- Inspecte les scripts avant exécution. N'installe pas de dépendance et ne modifie pas les fichiers suivis par Git sans autorisation.
- Exécute les contrôles disponibles et sûrs dans l'environnement, proportionnellement à la taille du projet.
- Ne prétends jamais avoir exécuté un contrôle si ce n'est pas le cas. Documente les limites de l'audit (historique incomplet, dépendances non vérifiées, etc.).
- Ne modifie aucun fichier du projet, sauf le rapport demandé. Attends la validation de l'utilisateur avant toute correction.

## 8. Rapport attendu

Le rapport doit contenir :

1. Résumé du projet : objectif, stack, architecture, maturité, date et commit audité.
2. Score global et détail des catégories et critères avec justifications.
3. Points forts.
4. Constats : identifiant unique (SEC-001, QUAL-001, DOC-001 ou REL-001), priorité, catégorie, emplacement (fichier et ligne si disponibles), problème, preuve, impact et correction proposée.
5. Plan d'action priorisé avec effort (faible, moyen, élevé) et dépendances entre actions.
6. Commandes et contrôles réellement exécutés, résultats et limites.
7. Verdict final, décompte par priorité, critères bloquants et trois prochaines actions prioritaires.

## 9. Génération du rapport HTML

Utilise le fichier [repository-audit-template.html](repository-audit-template.html) fourni avec ce prompt.

1. Crée une copie locale nommée `audit-report.html`, en dehors des fichiers suivis par Git.
2. Remplace uniquement les données JSON du bloc `audit-data`. Conserve la structure, les clés et le style du template.
3. Renseigne les métadonnées du projet et les 25 critères dans `ratings`. Chaque entrée contient la valeur de notation et sa justification : `[0.75, "preuve ou justification"]`.
4. Renseigne `findings` avec les clés `id`, `priority`, `category`, `location`, `title`, `evidence`, `impact`, `fix`, `effort` et `dependsOn` (tableau d'identifiants).
5. Renseigne `checks` (objets `command` et `result`), `limits` et `securityChecksIncomplete` (booléen).
6. Positionne `example` à `false`. Ne conserve aucune donnée fictive.
7. Échappe tous les caractères inférieurs à l'intérieur des chaînes JSON sous la forme `\\u003C` (notamment pour empêcher la fermeture du bloc script). Ne reproduis aucune donnée sensible.
8. Vérifie la validité du JSON et le fonctionnement du rapport si l'environnement le permet. Indique les vérifications impossibles.

Le template calcule automatiquement les scores, pondérations, statistiques et verdict. Il ne nécessite aucune dépendance externe ni serveur. Ne change pas ses règles de calcul.

Ne publie pas et ne committe pas le rapport d'audit sans autorisation explicite : il peut contenir des informations sur des vulnérabilités.

Présente un résumé de l'audit et le chemin du rapport généré. Réalise uniquement l'audit et attends ma validation avant toute modification du code.
