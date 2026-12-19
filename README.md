# JJ3D v4.11.97 — Vérification des produits hors production et accès JJ3D Data

- Le menu Hors production est recoupé avec **le même export d’état de l’application** que celui qui alimente la page Produits : tous les IDs et noms, pas de limite à #101.
- Affichage du nombre réel de produits actuellement chargés et du plus grand ID. Si le #197 manque de la session, une alerte explicite le signale au lieu de promettre que le menu est complet.
- Le menu se réactualise quand l’état évolue, lors des recherches et après la synchronisation.
- JJ3D Data : version de l’URL d’intégration alignée, lien direct toujours visible et statut de chargement.
- Références des scripts et feuilles de style conservées dans le ZIP, sans renommer app.js.
- Les changements de cette version ne modifient **aucune donnée** ni aucun stock avant une action de l’utilisateur.

Important : le test en production sur Firebase reste nécessaire. Une absence réelle de données du compte ne peut pas être résolue par le menu. Sauvegarder avant publication.


## v4.11.97 — Corrections ciblées
- Déplacer Hors production utilise le STOCK disponible, même si `printed` (historique) vaut 0. Le total historique ne devient jamais négatif et aucun filament n'est déduit deux fois.
- Marqueur visible « Moteur v4.11.97 » dans le formulaire Hors production pour vérifier le JavaScript exécuté. Si absent après publication, l'ancienne version est encore servie : ne pas refaire d'action sur le stock.
- JJ3D Data : « Compteur au 1er du mois ». Un relevé saisi + le compteur cumulé courant permet d'afficher le temps réel écoulé sur la Kobra X durant le mois courant. Le relevé est stocké UNIQUEMENT dans le navigateur de cet appareil (pas Firebase). Sans relevé ni impressions datées, le total du mois reste indéterminé, jamais inventé.
- Retrait du lien de secours en double dans la barre latérale : l'accès JJ3D Data reste dans le menu.
- Faire un export JSON avant le premier essai du déplacement.
