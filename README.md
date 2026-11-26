# dev-standards

Référentiel personnel de bonnes pratiques de développement logiciel : sécurité, maintenabilité, présentabilité et fiabilité.

L'objectif est de disposer de standards simples, indépendants de la stack technique, utilisables avec un agent de développement (Codex, Claude Code, etc.).

## Audit de repository

- [Prompt d'audit](audits/repository-audit.md) : méthode, barème, priorités et règles de publication.
- [Template HTML](audits/repository-audit-template.html) : rapport autonome avec données de démonstration.

| Catégorie | Points |
|---|---:|
| Sécurité | 35 |
| Qualité et maintenabilité | 30 |
| Présentabilité | 20 |
| Fiabilité et industrialisation | 15 |
| **Total** | **100** |

Un problème P0 ou P1 est bloquant avant publication, même lorsque le score est élevé. Une vérification essentielle manquante empêche un verdict définitif favorable.

## Utilisation

1. Ouvrir le repository à auditer dans son agent de développement.
2. Lui fournir le prompt et le template HTML de ce référentiel.
3. Lui demander d'appliquer le prompt au repository cible et de générer un fichier `audit-report.html` local, hors des fichiers suivis par Git.
4. Ouvrir le rapport dans un navigateur, puis sélectionner les corrections à réaliser.

Le template ne nécessite ni serveur, ni installation de dépendances. Il calcule les scores à partir des seules données JSON du rapport.

Les données de démonstration sont fictives. Le rapport réel peut révéler des faiblesses : ne pas le publier ou le committer sans vérification et autorisation.

## Principes

- Sécurité par défaut et protection des secrets.
- Simplicité, conventions cohérentes, responsabilités claires.
- Recommandations proportionnées à la maturité du projet.
- Constats justifiés, vérifications reproductibles et limites explicites.
- Aucune modification du code pendant l'audit sans validation.

Ce référentiel a vocation à évoluer progressivement, sans imposer de complexité superflue.
