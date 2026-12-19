# JJ3D v4.12.02 — Temps mensuel : historique + rattrapage

- Temps du mois : toutes les impressions datées, y compris les productions initiales des nouvelles fiches et les entrées hors production non liées à une impression déjà comptée.
- Les fiches historiques sans date ne peuvent pas être affectées à décembre par magie : panneau « Heures de fabrication manquantes » pour ajouter les heures non suivies, sans toucher au stock ni aux bobines.
- Depuis JJ3D Data ouvert DANS l’Atelier, le rattrapage passe par le stockage JJ3D et la synchronisation Firebase habituelle. L’accès pleine page est en lecture seule pour ces ajustements.
- Export/import, état Firebase et sauvegarde comprennent `timeBackfills`. Relecture instantanée dans JJ3D Data.
- Attention : n'ajoute pas d'heures déjà présentes dans l'historique pour éviter un double comptage. Aucun compteur machine ne permet de reconstruire les heures passées sans relevé de début de mois.

Exportez une sauvegarde JSON avant toute mise à jour. Aucun test en écriture sur Firebase réel.
