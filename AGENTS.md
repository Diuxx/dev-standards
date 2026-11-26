# AGENTS.md

Ce dépôt contient des standards et des outils d'audit réutilisables, indépendants du langage.

- Conserver des prompts simples, explicites et proportionnés au projet audité.
- Maintenir la cohérence des identifiants, pondérations et règles de verdict entre le prompt et le template HTML.
- Garder le template autonome, sans CDN ni dépendance externe. Séparer clairement ses données JSON et sa présentation.
- Ne jamais rendre de données d'audit non fiables via innerHTML ; utiliser textContent et les API DOM sûres.
- Ne pas publier de secrets ni de rapports portant sur un projet réel sans autorisation.
- Tester les comportements modifiés : score, critères non applicables/non vérifiés, blocages P0/P1 et filtres.
- Documenter les vérifications effectuées et les limites restantes.
