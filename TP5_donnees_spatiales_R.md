# Semestre 4 M2 QuEST - TP5

**Auteur :** Jean-Baptiste Fagot  
**Date :** 18/03/2026

---

## Préalable

- Installer **R** puis **RStudio**
- Ouvrir **RStudio**
- Définir le projet (répertoire courant)
- Ouvrir un nouveau script
- Installer le package **tidyverse**
- Charger en mémoire le package **tidyverse**
- Démarrer le TP

---

## Raccourcis clavier très utiles

- Exécuter une sélection / ligne : `Ctrl + Entrée`
- Commenter / décommenter une ligne : `Ctrl + Shift + C`
- Dupliquer une sélection / ligne : `Ctrl + Shift + D`
- Monter ou descendre une ligne : `Alt + flèche haut` ou `Alt + flèche bas`
- Ajouter un piping : `Ctrl + Shift + M`

---

## Exemple d’en-tête de script

```r
#### Description ####
# Date : 2022-11-23
# Auteur : Jean-Baptiste Fagot
# Objectif : Proposition de correction du N6 TP1
# Problèmes :
# À faire :
# Notes :
```

---

## Démarche de débuggage

Exécuter ligne par ligne : ligne 1, puis ligne 1 à 2, puis ligne 1 à 3, etc., jusqu’à l’endroit où ça bugge.

---

## Exercice

L’objectif de cette double séance est de s’initier à la manipulation de données spatiales sous **R**.

Différents packages de traitement de données spatiales existent historiquement sous R. Ils présentent toutefois le désagrément d’être difficilement compatibles entre eux. Une harmonisation a été opérée ces dernières années :

- les **données vectorielles** doivent être traitées à l’aide du package **sf** ;
- les **données matricielles** via le package **terra**.

Ces deux packages sont compatibles avec le **tidyverse**.

---

## Bibliographie

- *Spatial Statistics for Data Science: Theory and Practice with R*, Paula Moraga

---

## Outils génériques

Le package **mapview** peut être utilisé afin de réaliser un affichage rapide et dynamique de données spatiales pour les appréhender facilement.

```r
mapview::mapView(leves_1, color = "red") +
  mapview::mapView(transects_1, color = "blue") +
  mapview::mapView(points_projetes_sur_transect, color = "orange")
```

---

# Données vectorielles

## Outils et fonctions génériques

- Les formats propres au package **sf** sont `sf` (*simple feature*), `sfc` (*simple feature collection*) et `sfg` (*simple feature geometry*).
- Les vignettes du package **sf** mentionnées dans le document sont :
  - Aide générale
  - *Simple Features for R*
  - *Reading, Writing and Converting Simple Features*
  - *Manipulating Simple Feature Geometries*
  - *Manipulating Simple Features*
  - *Plotting Simple Features*
  - *Miscellaneous*
  - *Spherical geometry in sf using s2geometry*

## Lecture / écriture

Il est possible de lire et d’écrire des données spatiales avec `st_read()` et `st_write()`.

## Créer un objet spatial

### Créer un objet spatial XY

```r
tribble(
  ~id, ~point_coord_x, ~point_coord_y,
  1, 903246.95, 6688821.93,
  2, 903312.67, 6688860.88
) %>%
  st_as_sf(
    coords = c("point_coord_x", "point_coord_y"),
    crs = 2154,
    dim = "XY",
    remove = FALSE
  )
```

## Spatialiser / déspatialiser un objet

```r
mon_data_frame_non_spatial %>%
  sf::st_as_sf(
    coords = c("chsta_coord_x", "chsta_coord_y"),
    remove = FALSE
  ) %>%                       # spatialiser l'objet avec les coordonnées pour les points
  st_set_crs(27572) %>%       # fixer le CRS
  st_transform(2154) %>%      # modifier le CRS
  mutate(chsta_coord_x = st_coordinates(.)[, 1]) %>%
  mutate(chsta_coord_y = st_coordinates(.)[, 2]) %>%
  st_drop_geometry()          # supprimer la géométrie
```

## Extraire des informations

### Extraire les coordonnées

```r
stations_wgs84 <-
  stations %>%
  st_transform(4326) %>%
  mutate(latitude = st_coordinates(.)[, 2]) %>%
  mutate(longitude = st_coordinates(.)[, 1])
```

### Extraire des longueurs, distances et superficies

- `st_length()` : longueurs
- `st_distance()` : distances entre objets
- `st_area()` : superficies

```r
data_to_add_surfaciques_3 %>%
  mutate(surface = st_area(geom)) %>%    # en m^2
  st_drop_geometry() %>%
  mutate(surface = units::set_units(surface, ha))  # en hectares
```

## Représentation spatiale

### Représentation simple

```r
ggplot(EPCI) +
  geom_sf(aes(fill = EPCI_nom_tpcomm_commune_insee)) +
  annotation_scale(location = "br", width_hint = 0.15, pad_x = unit(0.25, "cm")) +
  annotation_north_arrow(location = "tl", height = unit(0.75, "cm"), width = unit(0.75, "cm"))
```

### Fixer l’emprise spatiale

```r
gg <- gg +
  coord_sf(
    xlim = c(870000, 940000),
    ylim = c(6640000, 6680000),
    crs = 2154,
    datum = sf::st_crs(2154)
  )
```

### Ajouter un fond de carte

Utilisation du package **basemaps** pour afficher des fonds de carte avec possibilité d’ajouter des couches **ggplot2** par-dessus.

Types de fonds mentionnés dans le document :

- Données **OSM** : vue classique, `OpenTopoMap`
- Données **mapbox** : `satellite`, `hybrid`, `streets`, `terrain`
- Données **osm_stamen** : `toner`, `watercolor`
- etc.

```r
stations_wgs84 <-
  stations %>%
  st_transform(4326) %>%
  mutate(latitude = st_coordinates(.)[, 2]) %>%
  mutate(longitude = st_coordinates(.)[, 1])

# Fond de carte
bbox_recherchee <-
  c(
    left = st_bbox(stations_wgs84)[1] %>% as.numeric() %>% round_any(0.1, floor) - 0.05,
    bottom = st_bbox(stations_wgs84)[2] %>% as.numeric() %>% round_any(0.1, floor),
    right = st_bbox(stations_wgs84)[3] %>% as.numeric() %>% round_any(0.05, ceiling),
    top = st_bbox(stations_wgs84)[4] %>% as.numeric() %>% round_any(0.05, ceiling)
  )

ggglobal <- ggmap(get_stamenmap(bbox_recherchee), maptype = c("terrain-labels"))
# Les différents types de carte ne semblent pas fonctionner à cette échelle

ggglobal <- ggglobal +
  geom_sf(data = stations_wgs84, color = "#b4d012", fill = NA)

# , size = 0.2

ggglobal
```

## Traitements spatiaux

De manière générale, comme sous **PostGIS**, on peut trouver deux syntaxes de fonctions, qui n’auront pas les mêmes rendus :

- `st_intersects()` : calcule un **prédicat**, donc renvoie `TRUE` ou `FALSE` par paire d’objets entre les deux jeux de données en entrée.
  - Voir l’aide de `geos_binary_pred` pour les différentes fonctions existantes.
- `st_intersection()` : calcule une **géométrie**, donc renvoie une autre géométrie correspondant au résultat de l’opération demandée, par paire d’objets entre les deux jeux de données en entrée.
  - Les temps de calcul seront donc beaucoup plus longs.
  - Voir l’aide de `geos_binary_ops` pour les différentes fonctions existantes.

Les noms de fonctions sont souvent identiques à ceux présents sous **PostGIS**.

### Jointure

- nombreux exemples de jointures spatiales avec **sf**
- `st_join()`
- `st_intersection()`

### Filtrage spatial

```r
bases_rtk_modifiees %>%
  st_filter(zone_recherchee)  # polygone dans lequel on souhaite conserver les données
```

### Transformation des formats de géométrie

Transformation d’un type de géométrie vers un autre (`MULTIPOINT` -> `POINT`, etc.) avec `st_cast()`.

### Création de lignes entre des points avec un identifiant commun

```r
group_by(id) %>%
  st_cast("LINESTRING")
```

### Autres opérations utiles

- `st_buffer()` : buffer
- `st_centroid()` : centroïdes
- `st_nearest_points()` : ligne la plus proche entre deux objets

```r
points_1 %>%
  st_nearest_points(transects_1)
# On obtient des LINESTRING avec le point de départ et d'arrivée
# de la plus courte distance entre chaque point et le transect
```

---

# Données matricielles

## Références

- Liste thématique des fonctions du package **terra**
- Travail à partir de :
  - la **BD Alti 25 mètres (IGN)** pour le département du Jura : `https://geoservices.ign.fr/bdalti`
  - les bassins versants topographiques de la **BD TOPAGE** - millésime 2022

## Importation des données

```r
library(terra)

bv <- read_sf("./data/BassinVersantTopographique.geojson")
mnt <- rast("./data/BDALTIV2_25M_FXX_0875_6675_MNT_LAMB93_IGN69.asc")

mnt
# class : SpatRaster
# size : 1000, 1000, 1 (nrow, ncol, nlyr)
# resolution : 25, 25 (x, y)
# extent : 874987.5, 899987.5, 6650012, 6675012 (xmin, xmax, ymin, ymax)
# coord. ref. :
# source : BDALTIV2_25M_FXX_0875_6675_MNT_LAMB93_IGN69.asc
# name : BDALTIV2_25M_FXX_0875_6675_MNT_LAMB93_IGN69

mnt %>% crs()  # il n'y a pas de CRS
# [1] ""

crs(mnt) <- "epsg:2154"  # on l'attribue

nrow(mnt)  # number of rows
# [1] 1000

ncol(mnt)  # number of columns
# [1] 1000

dim(mnt)   # dimension
# [1] 1000 1000 1

ncell(mnt) # number of cells
# [1] 1e+06
```

## Représentation de données

```r
library(tidyterra)

ggplot() +
  geom_spatraster(data = mnt) +
  geom_sf(data = bv, color = "red", fill = NA) +
  annotation_scale(location = "br", width_hint = 0.15, pad_x = unit(0.25, "cm")) +
  annotation_north_arrow(location = "tl", height = unit(0.75, "cm"), width = unit(0.75, "cm"))
```

## Extraction de données brutes

- Valeurs de pixels
- Découpage en rasters plus petits

```r
coordonnees_mnt_bv <-
  mnt %>%
  terra::extract(bv, xy = TRUE)

mnt_decoupe_bv <-
  mnt %>%
  crop(bv)

ggplot() +
  geom_spatraster(data = mnt_decoupe_bv) +
  geom_sf(data = bv, color = "red", fill = NA)
```

## Extraction de données calculées

Exemples mentionnés :

- pente
- texture du sol
- etc.

```r
pente <- terrain(mnt, "slope", unit = "radians")
aspect <- terrain(mnt, "aspect", unit = "radians")
ombrage <- shade(pente, aspect, 10, 340)

ggplot() +
  geom_spatraster(data = ombrage, show.legend = FALSE) +
  scale_fill_gradientn(
    colours = grey(0:100 / 100),
    na.value = "transparent"
  )
```

## Polygonisation de données

```r
library(tidyterra)
library(metR)
library(geomtextpath)

ggplot(mnt) +
  geom_spatraster_contour(data = mnt, breaks = seq(100, 1000, 50)) +
  geom_sf(data = bv, color = "red", fill = NA)
```

Exemple de bloc commenté présent dans le document :

```r
# geom_textcontour(z = "BDALTIV2_25M_FXX_0875_6675_MNT_LAMB93_IGN69")
# geom_text_contour(
#   # aes(x, y, z = elevation),
#   # aes(z = "BDALTIV2_25M_FXX_0875_6675_MNT_LAMB93_IGN69"),
#   # aes(x, y, z),
#   check_overlap = TRUE,
#   stroke = 0.2,
#   stroke.colour = "white"
# ) +
# labs(
#   title = "Labelling contours",
#   width = 2,
#   x = "", y = ""
# )
```

---

## Perspectives

- Calculer des séries temporelles de **NDVI** à partir de données **Copernicus**
- Bel exemple d’utilisation de données **OSM** avec affichage sous **ggplot2**
- Calcul d’itinéraires à partir de données **OSM**
  - utilisation du package **osrm** et d’une ressource complémentaire mentionnée dans le PDF
- Trajets, isochrones, courbes de pente, etc. : **openrouteservice** et **openrouteservice avec R**
- Etc.

---

## Remarque

Ce document Markdown est une reprise structurée du PDF source pour un usage GitHub. Certains liens mentionnés dans le PDF ne comportaient pas d’URL explicite dans le texte extrait ; ils ont donc été conservés comme références textuelles plutôt que convertis en hyperliens.
