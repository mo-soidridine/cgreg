# Cgreg

Cgreg calcule des indices de ségrégation résidentielle et des statistiques d'autocorrélation spatiale, directement dans le navigateur, sans installation. Les données importées restent sur votre ordinateur : elles ne sont envoyées à aucun serveur.

Il est aussi possible d'obtenir des données et des contours officiels directement dans Cgreg. Dans ce cas, Cgreg transmet seulement à l'Insee, à l'IGN et à geo.api.gouv.fr le territoire recherché ou des codes de communes et de départements.

## Fonctions

- **Indices unigroupes, intergroupes et multigroupes** : dissimilarité, Gini, entropie, Atkinson, isolement, interaction, concentration, centralisation, regroupement.
- **Autocorrélation spatiale** : I de Moran, LISA, Getis-Ord Gi*, Geary local, Moran local bivarié, join count local.
- **Mesures locales cartographiables** : quotients de localisation, écarts standardisés, diversité de Shannon et de Simpson, indices locaux de Feitosa.
- **Données Insee** : l'analyse peut se faire sans importer de fichier, depuis le menu **Fichier → Données Insee**. Cgreg y utilise des API publiques (Insee, IGN, geo.api.gouv.fr), des fichiers lus sur data.gouv.fr et des données intégrées à ce dépôt. Voir [Sources de données](#sources-de-données).
- **Contours de l'IGN** : ajoutés à un tableau Excel ou CSV d'après ses codes Insee.
- **Exports** : Excel, CSV, GeoJSON, SVG et PNG.

## Utilisation

1. Ouvrir Cgreg : **https://mo-soidridine.github.io/cgreg/**
2. Charger des données de l'Insee (**Fichier → Données Insee**) ou importer les siennes (GeoJSON ou Shapefile avec ses fichiers `.shp`, `.shx`, `.dbf` et `.prj`, éventuellement dans un `.zip`, CSV ou Excel). Possibilité de réaliser une jointure si nécessaire.
3. Choisir les groupes de population à comparer, en effectifs.
4. Choisir les indices ainsi que leurs paramètres.
5. Lancer l'analyse en cliquant sur **Calculer les indices**.

Le [manuel d'utilisation (PDF)](https://mo-soidridine.github.io/cgreg/manuel.pdf) décrit chaque étape avec des captures d'écran et des exemples. Les formules et les références sont détaillées dans le menu **Aide** de l'application.

Pour l'utiliser hors ligne, télécharger le dépôt (**Code → Download ZIP**), l'extraire et ouvrir `index.html`. Une connexion reste nécessaire pour les données de l'Insee et les contours de l'IGN.

## Sources de données

| Données | Années | Échelles | Source | Accès |
|---|---|---|---|---|
| Recensement de la population | 2023 | Iris, grand quartier, commune, département | Insee | API Melodi |
| Recensement de la population | 2012, 2017 | Commune, département | Insee | API Melodi |
| Recensement de la population : population, âge, catégories socioprofessionnelles, immigrés, nationalité | 2012, 2017 | Iris, grand quartier | Insee, IGN | Intégré au dépôt |
| France métropolitaine par commune : population et catégories socioprofessionnelles | 2023 | Commune | Insee, IGN | Intégré au dépôt |
| Revenus et pauvreté (Filosofi) | 2023 | Commune, département | Insee | API Melodi |
| Revenus et pauvreté (Filosofi) | 2017 à 2021 | Commune | Insee | Fichier à télécharger |
| Revenus et pauvreté (Filosofi) | 2013 à 2015, 2017 à 2021 | Iris | Insee | Fichier à télécharger |
| Fichier détail Individus | 2020, 2021 | Iris, grand quartier, commune | Insee | Lecture à distance sur data.gouv.fr |
| Fichier détail Individus | 2022, 2023 | Iris, grand quartier, commune | Insee | Fichier à télécharger |
| Fichier détail Logements | 2022, 2023 | Iris, grand quartier, commune | Insee | Fichier à télécharger |
| Contours | Actuels | Iris, commune, département | IGN | API Géoplateforme |
| Listes des unités urbaines et des aires d'attraction, noms des grands quartiers | Actuels | | Insee | Intégré au dépôt |
| Recherche de territoires | Actuels | Commune, intercommunalité, département, région | geo.api.gouv.fr | API Découpage administratif |

- **API** : les données sont demandées au moment de l'analyse. Une connexion est nécessaire.
- **Intégré au dépôt** : les données sont dans le dossier `lib`. Elles ne changent pas tant que le dépôt n'est pas mis à jour.
- **Fichier à télécharger** : le fichier est à récupérer sur le site de l'Insee, puis à ouvrir dans Cgreg. Il reste sur votre ordinateur.

En 2012 et 2017, les effectifs d'immigrés et d'étrangers par commune sont calculés à partir des Iris intégrés au dépôt ; ils ne sont pas proposés par département.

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
