# Carnet de pronos

Application web d'une seule page (HTML, CSS et JavaScript, sans dépendance) pour suivre ses pronos sportifs : mise, montant gagné, solde, ratio de victoire, photo du ticket, statistiques par période, calendrier, catégories, bankroll et export/import CSV.

## Utilisation

- Ouvrir `index.html` dans un navigateur, ou publier le dépôt avec GitHub Pages (Settings > Pages > branche `main`, dossier `/root`).
- Les données sont enregistrées dans le `localStorage` du navigateur : elles restent sur l'appareil et ne sont pas synchronisées.
- Les photos sont réduites et stockées dans le navigateur (environ 5 Mo disponibles au total).

## Limites en dehors de Claude

La version hébergée dans Claude enregistre les données dans le compte de l'utilisateur et propose l'export CSV par téléchargement. Hors de Claude, ces fonctions ne sont pas disponibles : le bouton « Exporter en CSV » est masqué et les données restent locales à l'appareil.
