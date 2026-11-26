# Documentation de repository

Agis comme un développeur senior chargé de produire une documentation claire, fiable et exploitable par un nouveau contributeur.

## Objectif

Permettre à une personne de comprendre le projet, de l'installer, de le configurer, de le lancer et de contribuer sans connaissance préalable excessive. Adapter le niveau de détail à sa taille et à sa maturité.

## 1. Analyse

- Lis AGENTS.md et la documentation existante.
- Inspecte les manifestes, fichiers de configuration, scripts, points d'entrée, tests et fichiers de déploiement.
- Identifie le rôle, la stack, les versions effectivement requises, les prérequis et les commandes réellement disponibles.
- Repère les instructions obsolètes, incohérences, omissions et doublons.
- Distingue ce qui est vérifié de ce qui est supposé. Ne déduis pas une fonctionnalité simplement de son nom.

## 2. Contenu du README

Adapte les sections suivantes à ce qui est réellement applicable :

1. **Présentation :** objectif, public cible, principales fonctionnalités et état du projet.
2. **Stack technique :** technologies, prérequis et versions requises.
3. **Installation :** étapes reproductibles, dépendances et commandes.
4. **Configuration :** variables d'environnement, valeurs d'exemple sûres et services requis.
5. **Utilisation :** lancement, exemples et comportement attendu.
6. **Architecture :** responsabilités principales et structure des dossiers utiles.
7. **Tests :** commandes et périmètre des contrôles disponibles.
8. **Build et déploiement :** procédures existantes, uniquement si applicables.
9. **Contribution :** conventions et workflow réellement utilisés.
10. **Licence :** mentionner uniquement une licence existante et vérifiée ; ne pas en choisir une à la place du propriétaire.

Pour un petit script, un README court peut suffire. Pour une application plus conséquente, sépare les procédures longues dans docs/ si cela améliore la navigation.

## 3. Règles éditoriales et de sécurité

- Respecte la langue, le ton et le format de la documentation existante, sauf demande contraire.
- Utilise des titres explicites, des liens relatifs vérifiables et des exemples minimaux.
- Préfère les commandes copiables et précise le shell ou le système concerné lorsque nécessaire.
- Ne reproduis ni secrets, ni identifiants sensibles, ni données personnelles. Utilise des valeurs factices explicites.
- Ne publie pas d'informations internes, de rapports de vulnérabilités ou de captures sensibles.
- Ne documente jamais comme fonctionnel un comportement non confirmé. Signale les informations à vérifier.
- Ne duplique pas inutilement les informations déjà maintenues ailleurs.
- Ne modifie pas le code, les configurations, les dépendances ou la licence pour faire correspondre le projet à la documentation.

## 4. Exécution et contrôle

Propose d'abord les fichiers de documentation à créer ou à mettre à jour et la raison de chaque modification. Si l'utilisateur a explicitement demandé une mise à jour, applique-la dans ce périmètre ; sinon, attends sa validation.

Vérifie les chemins, liens relatifs, scripts, exemples de configuration et commandes en les confrontant au repository. Inspecte les scripts avant une exécution sûre et proportionnée ; n'installe pas de dépendance et ne déploie rien sans autorisation.

Ne publie ou ne committe pas les modifications sans autorisation explicite.

## 5. Rapport attendu

- Liste des fichiers créés ou modifiés.
- Résumé des sections ajoutées, corrigées ou retirées.
- Liste des vérifications réellement effectuées et de leurs résultats.
- Informations manquantes ou non vérifiées.
- Suggestions facultatives pour améliorer la documentation.

La documentation doit refléter le projet tel qu'il existe, pas tel qu'il pourrait exister.
