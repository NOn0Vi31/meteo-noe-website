# Météo Noé et Sundhouse

Site météo statique hébergé par GitHub Pages, en français, avec sélecteur de ville commun.

## Utilisation

- Site principal : `index.html` (Noé, Haute-Garonne, 31).
- Page alternative : `sundhouse.html` (Sundhouse, Bas-Rhin, 67).
- Le sélecteur de ville permet de passer de l'une à l'autre sans recharger la page.
- Bouton **Actualiser** et rafraîchissement automatique toutes les 15 minutes.
- Conditions actuelles, risques météo sur 24 h et prévisions sur 5 jours présentés en tableaux.
- Carte interactive centrée sur la ville choisie.

## Sources et limites

- **Open-Meteo** : températures, conditions, précipitations, rafales et prévisions, sans clé API.
- **OpenStreetMap / Leaflet** : fond cartographique et repère de ville, pas de radar météo.
- **Météo-France** : lien vers la vigilance officielle du département (31 ou 67). Les niveaux officiels ne sont pas récupérés automatiquement.
- Les orages sont estimés à partir des codes météo horaires des prochaines 24 h ; l'absence d'orage prévu ne garantit pas l'absence de risque.
- Le risque de **grêle n'est pas calculé**. Consultez la vigilance officielle.
- Les rafales à 60 et 80 km/h sont des seuils indicatifs internes, pas des seuils de vigilance officiels.
- Les coordonnées des villes sont approximatives.

## Fichiers

| Fichier | Utilité |
|---|---|
| `index.html` | Page initiale Noé |
| `sundhouse.html` | Page initiale Sundhouse |
| `app.js` | API météo, sélecteur, tableaux, carte |
| `style.css` | Styles et tableaux adaptatifs |
| `README.md` | Documentation |

## Publication

Dans GitHub : **Settings → Pages → Deploy from a branch → `gh-pages` → `/ (root)`**.

Adresse du site : `https://<scrubbed-url-domain>/meteo-noe-website/%60

Aucune compilation, aucun secret et aucun backend requis. Les services externes doivent être accessibles depuis le navigateur.
