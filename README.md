# JJ3D v4.12.00 — Ajustements inventaire et production

Cette archive est le site complet, basé sur v4.11.99, incluant Atelier et Boutique.

## Changements
- Badge « Facture payée » non compressible.
- Nouvelle fiche produit AVEC stock : allocation automatique des grammes aux bobines compatibles, production initiale datée (temps × unités) et enregistrement atomique bobines + impression + catalogue. Une fiche à stock 0 ne consomme rien. Convertir une impression préexistante ne débite pas de nouveau.
- Nouveau paiement complet / facture payée : déduction du stock catalogue liée à des IDs de produits, avec marqueur d'idempotence et protection des factures anciennes et factures liées à une vente déjà enregistrée. Annulation et ajustement d'une facture suivie rétablissent uniquement la différence. Lignes libres sans ID produit : pas de déduction par nom.
- JJ3D Data : durée mensuelle des impressions datées, y compris les productions initiales de nouvelles fiches, et mention que d'anciennes productions peuvent être manquantes.

## Limites importantes
- Les factures payées avant cette version ne sont JAMAIS déduites rétroactivement.
- Une facture brouillon ne réserve pas le stock : seules les nouvelles factures payées modifient le stock.
- Une simple modification manuelle du nombre « en stock » ne crée pas automatiquement d'impression. Utiliser « + Impression » pour une nouvelle production d'un produit existant.
- Aucun test en écriture sur ton véritable compte Firebase n'a été réalisé.

Avant publication : exporter la sauvegarde JSON complète. Tester un nouveau produit avec faible quantité et une nouvelle facture brouillon puis payée sur des données de test.
