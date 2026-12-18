# JJ3D v4.11.82 — RÉPARATION DU CHARGEMENT

**Correctif urgent de la version 4.11.81** : la page n’était plus stylisée et restait bloquée sur « Chargement de JJ3D ».

- Les chemins d'origine `css/style.css` et `js/app.js` sont rétablis dans `index.html` et `sw.js`.
- Le cache PWA passe à `printpilot-static-v4.11.82` et les URLs des scripts/feuilles de style portent `?v=4.11.82`.
- Les fichiers temporaires `css/style-v4.11.81.css` et `js/app-v4.11.81.js` ne sont plus nécessaires.
- Le dashboard épuré de la version précédente, le relevé Kobra X (1 431,6 h déclaré) et la saisie des kilos réels sont conservés.
- Aucune donnée Firestore n'est modifiée par ce ZIP.

## Installation sur GitHub Pages

**Déployer TOUT le contenu du ZIP, y compris les répertoires `css/` et `js/`.** Vérifier que GitHub Actions termine et que les fichiers `https://jackkk220033.github.io/printpilot-3d/css/style.css` et `https://jackkk220033.github.io/printpilot-3d/js/app.js` répondent bien.

En cas de page blanche : effectuer Ctrl+Maj+R sur le site et vérifier que `css/style.css?v=4.11.82` et `js/app.js?v=4.11.82` retournent HTTP 200 dans l'onglet Réseau des outils développeur. Ne pas effacer les données du site/localStorage sans sauvegarde préalable.
