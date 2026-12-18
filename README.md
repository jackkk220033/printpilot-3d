# JJ3D v4.11.81 — Dashboard et compteurs corrigés

- Page Tableau de bord véritablement simplifiée : 4 cartes et 4 panneaux (pas les dizaines de statistiques Excel).
- Les anciennes statistiques restent accessibles via **Voir toutes les statistiques détaillées**.
- Carte **Compteur Kobra X** : dernier relevé déclaré, initialement 1 431,6 h le 17 décembre 2026. Non connecté automatiquement à la machine.
- Carte **Filament réellement utilisé** : demande une saisie manuelle (en kg) dans **Outils & statistiques → Imprimantes → Kobra X → Modifier la fiche**. Sans relevé réel, indique *À renseigner* et affiche l'estimation de l'inventaire à part. N'invente pas un total réel.
- Les statistiques Excel et heures d'impression saisies sont des données historiques distinctes du compteur machine.
- **Cache navigateur corrigé** : fichiers `js/app-v4.11.81.js` et `css/style-v4.11.81.css` à URLs nouvelles afin d'éviter qu'une ancienne PWA conserve l'ancienne page.
- Atelier, Boutique, onglets HTML et service worker : même version.
- Conserver les dossiers `js/`, `css/` et les fichiers versionnés dans la racine du dépôt GitHub Pages. Ne pas modifier la base de données lors du déploiement.
- Après publication : vérifier que le tableau comporte la mention **JJ3D · VUE ESSENTIELLE · v4.11.81**. Sinon, GitHub Pages ou le navigateur servent toujours l'ancienne application : actualiser avec Ctrl+Maj+R, vérifier les fichiers Actions, éventuellement nettoyer les données mises en cache pour ce site sans effacer les données locales si non sauvegardées.
- Les données de stock et les factures ne sont pas changées par cette mise à jour.
