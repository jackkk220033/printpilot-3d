# JJ3D v4.11.84 — Dashboard style Les Tricots de Jo (reprise propre)

- Fichiers de la dernière base au chargement confirmé (v4.11.80), avec **les noms habituels** `css/style.css` et `js/app.js`, jamais des fichiers versionnés renommés.
- Dashboard **vraiment refait** selon la structure du tableau de bord Les Tricots de Jo : navigation mois précédent/suivant, 4 cartes, graphique des ventes 6 mois, Top 5, Atelier en cours, Impression & filament, panneau de statistiques détaillées séparé.
- **Compteur réel Kobra X : 1 431,6 h** (dernier relevé fourni le 17 décembre 2026), distinct de 691 h historiques de production enregistrée. Mise à jour manuelle par fiche imprimante.
- **Filament réel : non renseigné** tant que le propriétaire n'a pas saisi une valeur (kg) dans la fiche imprimante. Le total **estimé** des impressions est présenté distinctement et clairement étiqueté. Il n'existe aucun accès au compteur réel des kg de filament depuis ce site.
- Règles : aucune modification aux transactions, stocks ou collections Firebase. Le tableau n'écrit aucune donnée; seuls les champs optionnels du profil imprimante enregistrent un relevé si l'utilisateur le saisit.
- Le `sw.js` actuel n'intercepte plus les HTML, CSS, JS afin d'éviter la page blanche par ressources incohérentes en cache.
- **Livraison complète** : remplacer tous les fichiers et dossiers, pas simplement la racine HTML. Atelier + Boutique v4.11.84.
- Validation inclut vérification de syntaxe JS, liens aux assets, essais navigateur local sur desktop/mobile, sans connexion à Firebase.


## v4.11.90 — JJ3D DATA
Nouvelle page **jj3d-data.html** avec le même agencement que le tableau de bord des Tricots de Jo, en couleurs JJ3D. Accessible depuis le menu Atelier sous Tableau de bord. Elle est indépendante et en lecture seule, n'altère aucune commande/facture/stock.
Données lues de Firestore `workspaces/{uid}.data` lorsque connecté; solution de repli localStorage du navigateur courant. En cas de déconnexion ou de données indisponibles, la page l'indique.
Ventes, profits, top cinq, canaux et commission calculés depuis les ventes non annulées/masquées; temps mensuel depuis impressions datées; stock depuis les produits enregistrés. L'historique des versements de commission n'est pas établi dans la vente standard : indiqué comme non suivi, sans inventer de paiement.

Pour charger l'interface, il faut publier TOUS les fichiers du ZIP (`jj3d-data.html`, `css/jj3d-data.css`, `js/jj3d-data.js` inclus).


## v4.11.90 — Classement hors production accessible
- Le bouton « Classer hors production » est affiché sur toutes les fiches produits, même si stock=0 ou fabriqués=0.
- Avec des unités fabriquées et disponibles : l’action existante « Déplacer des unités » est conservée.
- Sinon : classement administratif de la fiche (masquée du catalogue actif), sans toucher aux quantités, au temps, aux consommations ni aux ventes.
- Rétablissement possible depuis « Personnel / Échecs / Tests » → « Produits classés hors production ».
- Le filtre « hiddenOffProduction » déjà en place est réutilisé pour éviter les doubles statuts.


## 4.11.90 — JJ3D Data autonome
Les styles CSS, la configuration publique Firebase et le script JS de `jj3d-data.html` sont intégrés directement dans le HTML. La page n'a plus besoin de `css/jj3d-data.css` ni de `js/jj3d-data.js` pour afficher la grille. Les fichiers séparés sont conservés dans le site pour compatibilité. Les modules Firebase doivent pouvoir être accessibles via internet pour lire les données en direct. Le tableau classique est conservé.


## v4.11.90 — chargement forcé des boutons « Hors production »
- Correctif spécifique aux produits : le bouton est présent pour toute fiche active, y compris les produits créés aujourd'hui.
- Nouvelle ressource `js/app-v4.11.90.js` créée physiquement et référencée par `index.html` : évite la collision de cache avec l'ancien `js/app.js`.
- L'ancienne ressource `js/app.js` reste identique en solution de repli.
- Le code ne déduit pas de filament une seconde fois; le déplacement d'unités reste soumis à confirmation.
- La version affichée dans la Boutique est synchronisée.
- Les données Firebase et le stockage local ne sont pas modifiés au déploiement.


## v4.11.90 — Correctifs visuels et actions Produits
- `JJ3D Data` conserve son CSS ET son JavaScript intégrés au HTML : aucun asset spécifique à la page à charger pour obtenir la grille sombre.
- Navigation vers `jj3d-data.html?v=4.11.90` pour éviter le HTML ancien de la PWA.
- Grille 4 cartes, deux grands panneaux puis deux panneaux en dessous, responsive.
- Fiches de produits : bouton « ⚠ Hors production » avec stock et unités fabriquées, ou classement administratif si aucune unité fabriquée.
- `js/app-v4.11.90.js` existe réellement et est référencé dans `index.html`, sans dépendre de l'ancienne version en cache.
- Aucun changement apporté au schéma Firebase ni aux commandes.


### JJ3D v4.11.90 — Dashboard intégré
- JJ3D Data est accessible par le menu latéral à l’adresse `index.html#jj3d-data` (la page HTML autonome existe toujours).
- Mise en page intégrée dans la coque principale, iframe en lecture seule à hauteur dynamique.
- Le script principal utilise le chemin historique `js/app.js?v=4.11.90`; aucun chemin JavaScript inexistant.
- Boutons À imprimer et Ventes dans JJ3D Data redirigent le menu principal.
- Temps du mois : affiche une durée uniquement si des sessions datées existent dans le mois. Sans ces données, « — » plutôt que 0 h trompeur. Le relevé physique Kobra X reste séparé.
- Aucun stock ou vente modifié.
