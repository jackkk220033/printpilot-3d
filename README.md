# JJ3D v4.11.95 — Hors production : liste complète et boutons

- Les fiches de **tous les produits actifs**, même ceux avec 0 stock, affichent le bouton « Hors production » ainsi que « Retirer la fiche ».
- La liste déroulante de Personnel / Échecs / Tests vient du même tableau de produits que l’inventaire **sans limite de numéro ni filtre sur le compteur d’impressions**. Les numéros 102, 197 et futurs s’affichent, même si le stock est nul.
- Recherche par ID, nom et catégorie. Nombre total et ID le plus élevé affichés pour vérifier la liste.
- Le bouton de la fiche garde le produit présélectionné **même après hashchange/rechargement de la page**.
- « Déplacer les unités » exige du stock disponible, retire la quantité et ne redéduit pas le filament.
- « Retirer la fiche » masque la fiche sans changer stock, historique, filament ou ventes.
- Script principal publié à la fois comme `js/app.js` et `js/app-v4.11.95.js` (fichier réellement présent); le HTML référence ce dernier pour contourner le cache.
- Aucun changement aux données Firebase avant action utilisateur.

Sauvegarder les données JSON avant de publier. Testé localement avec des produits fictifs; Firebase en production non testé.


## v4.11.95 — Réparation 404
- index.html charge désormais `js/app.js?v=4.11.95` (fichier présent dans le ZIP) au lieu de `js/app-v4.11.94.js` qui répondait 404 sur GitHub Pages.
- cloud.js n'essaie pas de reprendre automatiquement la synchronisation si l'adaptateur de l'Atelier est manquant.
- **Déployer toute la racine du ZIP** (et pas le dossier parent) dans le dépôt GitHub Pages, incluant `js/app.js`.
- Aucun changement au format des données de vente, produit ou stock.
