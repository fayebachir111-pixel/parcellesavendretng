# Parcelles TNG

Parcelles TNG est une carte interactive qui présente les limites, les surfaces et les périmètres des parcelles du cabinet Touba Ndiouroul Geoservice. Elle permet de consulter les fiches des parcelles et d’ouvrir un itinéraire vers chacune d’elles.

## Consulter en local

Ouvrir `public/index.html` dans un navigateur. Aucune installation ni compilation n’est nécessaire. Une connexion Internet est requise pour charger Leaflet 1.9.4, les fonds de carte et les itinéraires Google Maps.

## Publication

Le site est écrit en HTML, CSS et JavaScript natifs. Netlify publie directement le dossier `public/` : sa page `index.html` s’affiche à la racine du site. Les données cadastrales sont intégrées dans cette page, sans serveur ni base de données.
