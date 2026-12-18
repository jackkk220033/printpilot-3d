# JJ3D v4.11.83 — Tableau de bord vérifié

Correction du chargement de l’ancien dashboard : les fichiers `js/app-v4.11.83.js` et `css/style-v4.11.83.css` sont désormais **présents** et explicitement chargés par `index.html`. Les fichiers originaux `js/app.js` et `css/style.css` sont conservés.

Accueil: quatre indicateurs en haut (ventes, profits, compteur réel Kobra X, filament réel si connu) et quatre grands panneaux. Statistiques historiques dans la page `Statistiques détaillées`. Le dernier relevé communiqué pour la Kobra X est de **1431,6 heures**, enregistré comme valeur initiale, modifiable dans `Hardware`. Les **691 h** sont des heures de production enregistrées, pas le compteur machine. Les **8,83 kg** sont une estimation issue de l'inventaire; ce ne sont pas un total réel prouvé. Sans relevé manuel en kg, le dashboard affiche **Non renseigné**.

Le service worker utilise désormais une nouvelle version de cache et des téléchargements réseau sans cache pour les fichiers statiques.

**Publier entièrement le contenu décompressé du ZIP à la racine du dépôt GitHub Pages, y compris `js/`, `css/` et `sw.js`.** Attendre GitHub Actions, puis recharger avec Ctrl+Maj+R. La page principale doit afficher `JJ3D · VUE ESSENTIELLE · v4.11.83`. Aucun changement de données. Sauvegarder les données JSON avant toute publication.

Vérifications locales: noms de fichiers HTML réels, présence des assets, `node --check` sur `app.js`, `app-v4.11.83.js`, `sw.js`, intégrité ZIP. **Pas de test réel du site GitHub/Firebase**.
