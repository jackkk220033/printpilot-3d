# JJ3D v4.11.93 — Hors production (stock réel)

- Correction de la liste déroulante : tous les produits actifs avec stock > 0 sont proposés, y compris les nouveaux produits #102 à #196 et suivants (pas de limite codée à #101).
- Le bouton « Déplacer hors production » des fiches produits ouvre directement Personnel / Échecs / Tests avec le produit préselectionné.
- Stock disponible détermine le maximum déplaçable, sans dépendre du compteur historique « unités fabriquées ».
- Le nombre « unités fabriquées » ne peut pas devenir négatif, et la restauration utilise la valeur réellement déduite.
- Action « Retirer la fiche » distincte et non destructive sur le stock, pour classer administrativement une fiche.
- Historique et filament existants conservés ; ne déduit pas une seconde fois les bobines.

Test local uniquement : déploiement GitHub Pages / données Firebase réelles non vérifiés. Sauvegarder les données JSON avant déploiement.
