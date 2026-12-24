# Cgreg

Cgreg calcule des indices de ségrégation résidentielle et des statistiques d'autocorrélation spatiale, directement dans le navigateur, sans installation. Les données importées restent sur votre ordinateur : elles ne sont envoyées à aucun serveur. Pour obtenir les données et les contours officiels, Cgreg transmet seulement à l'Insee, à l'IGN et à geo.api.gouv.fr le territoire recherché ou des codes de communes et de départements.

## Fonctions

- **Indices unigroupes, intergroupes et multigroupes** : dissimilarité, Gini, entropie, Atkinson, isolement, interaction, concentration, centralisation, regroupement.
- **Autocorrélation spatiale** : I de Moran, LISA, Getis-Ord Gi*, Geary local, Moran local bivarié, join count local.
- **Mesures locales cartographiables** : quotients de localisation, écarts standardisés, diversité de Shannon et de Simpson, indices locaux de Feitosa.
- **Données de l'Insee** : recensements de 2012, 2017 et 2023, fichiers détail et Filosofi, par Iris, commune ou département selon les données.
- **Contours de l'IGN** : ajoutés à un tableau Excel ou CSV d'après ses codes Insee.
- **Exports** : Excel, CSV, GeoJSON, SVG et PNG.

## Utilisation

1. Ouvrir Cgreg : **https://mo-soidridine.github.io/cgreg/**
2. Charger des données de l'Insee (**Fichier → Données Insee**) ou importer les siennes (GeoJSON ou Shapefile avec ses fichiers `.shp`, `.shx`, `.dbf` et `.prj`, éventuellement dans un `.zip`, CSV ou Excel). Possibilité de réaliser une jointure si nécessaire.
3. Choisir les groupes de population à comparer, en effectifs.
4. Choisir les indices ainsi que leurs paramètres.
5. Lancer l'analyse en cliquant sur **Calculer les indices**.

Les formules et les références sont détaillées dans le menu **Aide** de l'application.

Pour l'utiliser hors ligne, télécharger le dépôt (**Code → Download ZIP**), l'extraire et ouvrir `index.html`. Une connexion reste nécessaire pour les données de l'Insee et les contours de l'IGN.

## Vérification des calculs

Les indices non spatiaux et la plupart des indices spatiaux ont été contrôlés avec la bibliothèque Python [`segregation`](https://github.com/pysal/segregation) (PySAL).

## Licence

Cgreg est distribué sous [licence MIT](LICENSE) : chacun peut l'utiliser, le modifier et le partager librement, en conservant la mention de l'auteur.

Données incluses dans `lib` : recensements de la population (Insee), contours Iris (IGN-Insee), contours des communes ADMIN EXPRESS (IGN) et superficies des communes (geo.api.gouv.fr), réutilisés sous [Licence Ouverte](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Leurs contours et leur format ont été simplifiés.

Composants inclus, chacun sous sa propre licence :

| Composant | Licence |
|---|---|
| [D3](https://d3js.org) 7.8.5 | [ISC](lib/d3-LICENSE.txt) |
| [SheetJS](https://sheetjs.com) 0.20.3 | [Apache 2.0](lib/xlsx-LICENSE.txt) |
| [hyparquet](https://github.com/hyparam/hyparquet) 1.35.3 | [MIT](lib/hyparquet-LICENSE.txt) |
| Police [Inter](https://rsms.me/inter/) | [SIL OFL 1.1](fonts/Inter-LICENSE.txt) |
