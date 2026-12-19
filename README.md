# JJ3D v4.11.98 — Déplacement hors production / chargement fiable

- `index.html` contient le moteur `app.js` **intégré** : plus de risque d’un `index.html` en version 98 qui exécute un vieux `app.js` en cache.
- `js/app.js` est conservé pour référence et autres usages, mais la page Atelier démarre depuis le moteur intégré.
- Validation du transfert uniquement sur le stock disponible (`stock >= quantité`), même si `printed=0`.
- Le menu inclut tout le catalogue actif, sans limite de numéro.
- Les autres pages et le dashboard sont préservés.

## Déploiement
Publier le contenu du ZIP **à la racine** du dépôt. Vérifier « Moteur v4.11.98 · code intégré » dans Hors production. Sans cette mention, le navigateur charge une ancienne page HTML.
Ne pas supprimer les données Firebase ou les données du navigateur.
