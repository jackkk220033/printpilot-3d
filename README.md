# JJ3D v4.11.91 — Hors production, logo et JJ3D Data

- Bouton **Classer hors production** visible sur toutes les fiches produits actives dans Produits et Impressions, même si le compteur d’unités fabriquées n’est pas renseigné. Ce classement masque la fiche du catalogue actif **sans modifier les stocks, heures ni filaments**.
- **Déplacer des unités** est une action distincte lorsque les quantités stock et fabriquées le permettent; elle conserve les contrôles existants.
- Favicon JJ3D (`icons/icon-192.png`) déclaré sur toutes les pages et mis en cache avec version 4.11.91.
- JJ3D Data reste dans l’Atelier (`#jj3d-data`) avec menu gauche et graphique mensuel. `jj3d-data.html` est conservé comme page dédiée pour l’affichage embarqué.
- Retour aux chemins stables `js/app.js` et `css/style.css`; leur paramètre de version change.

## Vérifications
Tests de syntaxe JavaScript, présence des fichiers, test d’ouverture dans Chromium avec données locales fictives. Firebase réel et publication GitHub non testés.

Sauvegarde JSON avant publication. Publier tous les fichiers **et tous les sous-dossiers** à la racine du dépôt, sans ajouter un dossier enveloppe.
