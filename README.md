# JJ3D v4.11.92 — Hors production et JJ3D Data

## Corrections
- `Classer hors production` sur **toutes les cartes actives**. Le JS principal produit le bouton; un garde indépendant dans `index.html` l’insère si un vieux rendu produit l’omet.
- Le clic utilise la fonction existante de classement, et **ne déduit pas le stock ni le filament**.
- La page JJ3D Data intégrée conserve son iframe lors des synchronisations Firebase, au lieu de recommencer le chargement à chaque rendu.
- Accès de secours « Ouvrir en pleine page » dans la même page.
- Les chemins habituels des ressources ont été conservés; versions cohérentes des deux interfaces.
- Aucun changement aux données Firebase lors de la publication.

## Publication
Faire une sauvegarde JSON puis déployer tout le contenu du ZIP à la racine du dépôt GitHub. Ne jamais remplacer un dossier incomplet. Pour vérifier, afficher les boutons « Classer hors production » sur Produits et ouvrir JJ3D Data via le menu.

## Tests
Tests automatisés locaux uniquement, sans connexion aux données Firebase de production.
