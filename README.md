# José Wattelle — Portfolio

Portfolio de product designer UX/UI : [jo-wtl.github.io/portfolio/](https://jo-wtl.github.io/portfolio/).

## Structure

- `index.html` : HTML, CSS et JavaScript du site statique, sans framework ni build.
- Images à la racine : ressources du site, dont les WebP optimisés, les captures Closyz, la favicon et l’image Open Graph.
- `archive/originals/` : fichiers JPG originaux remplacés par des WebP et conservés sans modification.
- `.nojekyll` : publication statique sur GitHub Pages.

## Développement

Ouvrir `index.html` dans un navigateur ou servir le dossier avec `python -m http.server 8000`. Les polices Google Fonts (Inter Tight et Syne) et Lenis 1.1.20 sont actuellement chargés à distance ; le site prévoit un repli natif pour le scroll.

## Publication

GitHub Pages déploie la branche `main` depuis la racine. Tester les modifications sur desktop et à 375 px avant publication.

## Version actuelle

V1.3.1 — accessibilité, pause des animations, robustesse JavaScript, navigation, optimisation des images et contact. L’hébergement local de Lenis reste à traiter.
