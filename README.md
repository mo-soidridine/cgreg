# Cgreg

Cgreg calcule des indices de ségrégation résidentielle et des statistiques d'autocorrélation spatiale, directement dans le navigateur, sans installation. Les données importées restent sur votre ordinateur : elles ne sont envoyées à aucun serveur.

## Fonctions

- **Indices unigroupes, intergroupes et multigroupes** : dissimilarité, Gini, entropie, Atkinson, isolement, interaction, concentration, centralisation, regroupement.
- **Autocorrélation spatiale** : I de Moran, LISA, Getis-Ord Gi*, Geary local, Moran local bivarié, join count local.
- **Mesures locales cartographiables** : quotients de localisation, écarts standardisés, diversité de Shannon et de Simpson, indices locaux de Feitosa.
- **Exports** : Excel, CSV, GeoJSON, SVG et PNG.

## Utilisation

1. Ouvrir Cgreg : **https://mo-soidridine.github.io/cgreg/**
2. Importer les données (GeoJSON ou Shapefile avec ses fichiers `.shp`, `.shx`, `.dbf` et `.prj`, éventuellement dans un `.zip`, CSV ou Excel). Possibilité de réaliser une jointure si nécessaire.
3. Choisir les groupes de population à comparer, en effectifs.
4. Choisir les indices ainsi que leurs paramètres.
5. Lancer l'analyse en cliquant sur **Calculer les indices**.

Les formules et les références sont détaillées dans le menu **Aide** de l'application.

Pour l'utiliser hors ligne, télécharger le dépôt (**Code → Download ZIP**), l'extraire et ouvrir `index.html`.

## Vérification des calculs

Les indices non spatiaux et la plupart des indices spatiaux ont été contrôlés avec la bibliothèque Python [`segregation`](https://github.com/pysal/segregation) (PySAL).

## Licence

Cgreg est distribué sous [licence MIT](LICENSE) : chacun peut l'utiliser, le modifier et le partager librement, en conservant la mention de l'auteur.

Composants inclus, chacun sous sa propre licence :

| Composant | Licence |
|---|---|
| [D3](https://d3js.org) 7.8.5 | [ISC](lib/d3-LICENSE.txt) |
| [SheetJS](https://sheetjs.com) 0.20.3 | [Apache 2.0](lib/xlsx-LICENSE.txt) |
| Police [Inter](https://rsms.me/inter/) | [SIL OFL 1.1](fonts/Inter-LICENSE.txt) |
