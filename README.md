# JJ3D v4.11.96 — Vérification des produits hors production et accès JJ3D Data

- Le menu Hors production est recoupé avec **le même export d’état de l’application** que celui qui alimente la page Produits : tous les IDs et noms, pas de limite à #101.
- Affichage du nombre réel de produits actuellement chargés et du plus grand ID. Si le #197 manque de la session, une alerte explicite le signale au lieu de promettre que le menu est complet.
- Le menu se réactualise quand l’état évolue, lors des recherches et après la synchronisation.
- JJ3D Data : version de l’URL d’intégration alignée, lien direct toujours visible et statut de chargement.
- Références des scripts et feuilles de style conservées dans le ZIP, sans renommer app.js.
- Les changements de cette version ne modifient **aucune donnée** ni aucun stock avant une action de l’utilisateur.

Important : le test en production sur Firebase reste nécessaire. Une absence réelle de données du compte ne peut pas être résolue par le menu. Sauvegarder avant publication.
