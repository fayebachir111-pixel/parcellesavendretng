# Projet Parcelles TNG

- `public/index.html` est l’unique page du site. Elle contient le HTML en français, les styles, le visuel intégré et le JavaScript de la carte Leaflet.
- `netlify.toml` publie uniquement `public/`, sans installation, compilation ni serveur applicatif. Tout fichier dans ce dossier est destiné à être servi par Netlify.
- `CFG.parcels` contient les données cadastrales fournies. Les coordonnées des anneaux sont stockées dans l’ordre longitude, latitude ; le code les inverse pour Leaflet. Conserver l’ordre des parcelles pour préserver leur numérotation.
- Conserver le français pour les textes d’interface et documenter tout changement de dépendance cartographique dans `README.md`. Les fonds cartographiques restent fournis par des services externes.
