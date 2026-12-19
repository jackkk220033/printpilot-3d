# JJ3D v4.11.99 — Restauration du dashboard classique

La page **Tableau de bord** (`#dashboard`) affiche de nouveau **l'ancien tableau de bord complet** avec ses sections Production, Produits et valeur du stock, Filaments, Ventes et les statistiques habituelles.

**JJ3D Data** (`#jj3d-data`) reste la page séparée au style Jo, avec le menu de gauche.

La logique **Hors production v4.11.98** est identique : aucun changement à ses calculs, à ses validations ou aux produits. Aucune donnée Firebase modifiée par la mise à jour.

Le code de l'Atelier est intégré dans `index.html`, et sa copie `js/app.js` reste identique sur la fonction de dashboard. Publier tous les fichiers à la racine du dépôt GitHub Pages.

Vérification : intégrité du ZIP, syntaxe de l'application extraite, présence du menu JJ3D Data et séparation des deux dashboards. Le rendu sur les données réelles Firebase n'est pas vérifié.
