# José Wattelle — Portfolio V2 Kiosque

Site statique HTML/CSS/JavaScript, sans dépendance JavaScript externe ni build.

## Structure

- `index.html` : accueil Kiosque et carrousel 3D enrichi en JavaScript.
- `projet-*.html` : cinq numéros accessibles par des liens HTML natifs ; sommaire et retour au kiosque.
- `style.css` : styles partagés de l’accueil et des numéros.
- Les anciennes ancres de projets redirigent vers les pages dédiées avec JavaScript ; sans JavaScript, elles ciblent les liens directs.
- `assets/` : ressources graphiques Kiosque, y compris les PNG originaux des puces ; les WebP sont utilisés.
- `favicon.png` et `og-portfolio.jpg` : ressources SEO conservées depuis la V1.3.2, à actualiser visuellement lors de la phase UI si José le souhaite.
- `.nojekyll` : configuration GitHub Pages.
- `archive/v1.3.2/` : anciennes ressources de la V1, conservées sans modification, non chargées par Kiosque.
- `archive/originals/` : originaux JPG déjà archivés.

## Prévisualisation locale

Servir le dossier avec `python -m http.server 8000`. Les polices Syne et Inter Tight sont chargées depuis Google Fonts.

## Versions

- `main` : V2.4 Kiosque, publiée par GitHub Pages.
- `v2-kiosque` : intégration technique de la V2.
- V1.3.2 : dernière version complète accessible dans l’historique Git au commit `fa8437e7b8cfa0e88292990fd4ade195acb79293`.

Les textes provisoires et les visuels de projets restent à finaliser et les accords de publication à confirmer.
