# JJ3D v4.11.80 — Compteur réel Kobra X distinct du temps de production

- Le tableau de bord indique le dernier relevé réel communiqué pour l'Anycubic Kobra X : **1 431,6 heures, 17 décembre 2026**.
- Ce relevé n'est **pas** un compteur synchronisé en direct : il reste inchangé jusqu'à saisie manuelle d'un nouveau relevé.
- Dans la fiche de chaque imprimante, deux nouveaux champs permettent d'enregistrer le compteur affiché par la machine et la date du relevé. Le tableau de bord utilise alors la valeur enregistrée.
- Le temps de production historique (~691 h selon les données actuelles) reste visible séparément et ne doit pas être confondu avec les heures de vie de la machine.
- Aucune impression, vente, facture ou bobine n'est modifiée par ce changement.
- Atelier et Boutique sont mis à jour en v4.11.80.

# JJ3D v4.11.79 — Dashboard épuré, inspiré de Jo

- Quatre indicateurs essentiels en première ligne.
- Quatre panneaux : ventes mensuelles, meilleures ventes, éléments à surveiller et accès rapides.
- Toutes les anciennes statistiques conservées dans une **page séparée** (bouton « Voir toutes les statistiques détaillées »).
- Plus aucune liste massive de statistiques sur l’accueil.
- Ventes et profits filtrables par période; autres compteurs tirés de l’état actuel du site.
- Aucune écriture Firebase depuis le dashboard; pas de changement aux stocks, factures, ventes ou Boutique.
- Version 4.11.79 mise à jour sur Atelier et Boutique.
- Tester avec le compte connecté et rafraîchir la page après publication.

# JJ3D v4.11.79 — Nouveau tableau de bord inspiré de Jo

- Vue d’ensemble avec 4 cartes : ventes, profits estimés, unités vendues, temps imprimé.
- Filtre mensuel du journal des ventes (les montants et le Top 5 suivent le filtre).
- Graphique des ventes des 6 derniers mois (les ventes sans date ne figurent pas dans la courbe).
- Top 5 produits par chiffre d’affaires, statistiques atelier et stock, accès rapides.
- Toutes les anciennes métriques restent dans le panneau repliable « Afficher toutes les statistiques détaillées ».
- Aucune écriture de données nouvelle; graphiques calculés à partir des données locales/Firebase chargées par JJ3D.
- Ventes annulées et masquées comme doublons exclues.
- Les coûts et profits estimés ne remplacent pas une comptabilité officielle.
- Atelier et Boutique synchronisés à la version 4.11.79; pas de nouvelle dépendance.
- Avant publication : exporter une sauvegarde JSON. Après publication : rafraîchir (Ctrl+F5), se connecter, vérifier les montants et le filtre.

# JJ3D v4.11.79 — Journal des ventes : doublons masqués

- Corrige le Journal des ventes : une vente dont `status` est `duplicate` n’apparaît plus comme une vente normale.
- Le journal et les statistiques partagent désormais la même exclusion des doublons.
- Une zone repliable permet de retrouver et rétablir manuellement les doublons précédemment masqués, sans détruire des données.
- Aucune vente, facture ou stock n'est supprimé automatiquement.
- Préserve les fonctions de v4.11.76, incluant temps d'impression Boutique et filaments automatiques.
- Boutique et Atelier affichent v4.11.79.

**Avant publication :** exporter une sauvegarde JSON. Publication GitHub Pages des fichiers décompressés. Tester le journal sur la base Firebase réelle.

# JJ3D v4.11.79 — Filaments attribués automatiquement

## Ce qui change

- Quand tu enregistres une impression, tu choisis seulement la couleur (et le type de plastique) et tu entres les grammes réels consommés.
- Tu peux filtrer sur une marque si nécessaire. Sinon toutes les marques compatibles sont considérées.
- JJ3D prend les bobines par leur ordre existant dans l’inventaire; si l’une est insuffisante, il passe automatiquement à la suivante et enregistre les vrais IDs de bobines dans l’historique.
- « Bobine précise… » reste disponible pour forcer une bobine. Les anciennes impressions s'ouvrent en mode bobine précise afin de préserver les données historiques.
- Cette saisie est aussi disponible pour les entrées Personnel / Échecs / Tests, ainsi que pour les estimations de matière des fiches produits.
- Les déductions restent atomiques via les mécanismes existants de JJ3D; insuffisance de stock = aucune déduction. Une modification d’impression retourne d’abord les anciens grammes virtuellement avant le nouveau calcul.

## IMPORTANT

- JJ3D ne peut pas savoir quelle bobine est physiquement montée sur l’imprimante : il s’agit d’une règle d’affectation d’inventaire logique, pas d’une détection par capteur. Si tu as chargé une marque/bobine différente, choisis la marque ou « Bobine précise » pour conserver un suivi exact.
- Les grammes réels du slicer, y compris les supports/purges, doivent toujours être indiqués.
- Le calcul du coût de création d’un produit n’entraîne pas de déduction; seule l’impression terminée ou une entrée hors production enregistre une consommation.
- Fais une sauvegarde JSON avant de mettre à jour; teste un petit print et vérifie la déduction par bobine.
- Boutique/Atelier/Factures/Messages version 4.11.79.

# JJ3D v4.11.79 — Gestion PRO : 7 améliorations

**Fichier complet** à décompresser et publier sur GitHub Pages. Même numéro de version sur toutes les pages, y compris Boutique. Aucun abonnement requis.

## Nouvelle section Outils & statistiques → Gestion PRO
1. **Calculateur de prix** : coût filament + électricité + accessoires, marge cible et commission Boutique. Prix conseillé en simulation, paramètres enregistrables.
2. **Planning** : plages d'impression manuelles par machine avec avertissement de chevauchement et échéances issues des commandes personnalisées.
3. **Variantes** : regroupement visuel des fiches produits portant le même nom; stocks, prix et IDs individuels préservés.
4. **Contrôle qualité** : journal des inspections liées aux impressions avec résultat, date, coûts additionnels et notes.
5. **Liste d'achats** : suggestions pour bobines ≤200 g et hardware sous seuil; progression À acheter → Commandé → Reçu.
6. **Promotions** : simulation et enregistrement des rabais, dates et prix proposés, sans appliquer automatiquement le rabais aux ventes.
7. **Journal d'activité** : enregistrer les changements du module et les modifications significatives des tableaux produits, ventes, factures, clients et commandes après mise à jour. Export CSV.

## Sécurité des données
- Les données Gestion PRO sont rangées dans `extras.proTools`, synchronisées via le workspace JJ3D/Firebase existant, et incluses dans les sauvegardes JSON.
- **Aucune déduction de stock ni changement de facture** sur un simple calcul de prix, une inspection ou un rabais proposé.
- Les fonctionnalités de planification et de promotions ne déclenchent **pas** automatiquement de travail sur l'imprimante, de vente ou d'affichage public des rabais.
- Le journal est applicatif et non une preuve d'audit infalsifiable. Les autres modules Firebase, notamment Atelier+ et Boutique, ne sont pas encore entièrement instrumentés.
- Exporter un JSON avant la publication; vérifier la synchronisation Firebase puis tester d'abord avec des données non critiques.

## Vérifications
Tests syntaxiques JavaScript et intégrité du ZIP. Pas de tests live sur le compte Firebase ni sur smartphone.


## v4.11.79 — Boutique PRO
- Accueil Boutique : stock catalogue publié, nombre de produits, prochaines productions et bons à recevoir, nouveautés et raccourcis.
- Caisse Boutique : panier multi-articles, recherche par nom/ID, photos, quantités et total indicatif.
- Depuis les fiches produit / QR : ajouter à la caisse sans saisir le nom.
- Envoi de chaque ligne du panier comme demande de vente existante Firestore : pas de déduction automatique ni double caisse. En cas de succès partiel, seules les lignes non envoyées restent pour nouvelle tentative.
- Historique des déclarations envoyées affiché **localement et uniquement sur le même appareil**; les validations officielles restent dans l'Atelier, les règles Firestore n'autorisant pas la Boutique à consulter le registre des demandes.
- Réception des bons existante conservée : les envois ne se transforment pas en ventes.
- Numéro de version synchronisé sur Atelier, Boutique, autres pages.
- Sauvegarder les données JSON avant publication.
- Réception : bouton « Tout reçu » qui préremplit les quantités dans le formulaire existant; la validation administrateur demeure obligatoire.

## v4.11.79 — Espacement Boutique
- Plus d’espace sous « Ajouter au panier », sous la photo et avant le texte d’astuce.
- Espacement vertical plus généreux entre les cartes Caisse et Historique, ainsi que les cartes Accueil.
- Padding intérieur augmenté sur ordinateur et téléphone.
- Aucun changement aux ventes, stock ou logique Firebase. Historique local des déclarations conservé sous sa clé d’origine v4.11.72.

## v4.11.79 — Espacements des cartes Boutique corrigés
- Espacement vertical réel de 32 px entre sections Accueil et Caisse, via `display:flex` et `row-gap` sur leur conteneur.
- Espacement de 28 px sur mobile; espacement entre les deux colonnes de la caisse lorsque celles-ci s’empilent.
- Préserve le padding interne, les fonctions, les données et l’historique local des ventes.
- Boutique et Atelier sur la même version.


## v4.11.79 — Temps d'impression visible à la Boutique
- Le catalogue publié contient désormais `printMinutes` (minutes/unité), issu de `timeDays` des fiches Atelier. Les données de coûts, de filaments et de profits ne sont pas publiées.
- Temps d'impression affiché sous les couleurs dans les cartes du catalogue et dans la fiche détaillée ouverte depuis un QR.
- `Non renseigné` dans le détail si aucune durée valide; pas de fausse durée à zéro sur les cartes.
- Dans « À venir », durée prévue affichée si le planning possède un nombre de minutes positif. Cette durée est une prévision, non une mesure du temps réellement écoulé.
- Après publication de la nouvelle version, il faut **republier le catalogue depuis l'Atelier** pour mettre à jour les documents Firebase existants.
- Aucun changement du stock, des ventes ou des données privées; pas de nouvel abonnement.
