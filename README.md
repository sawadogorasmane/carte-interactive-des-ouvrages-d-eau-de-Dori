# Carte interactive des ouvrages d'eau potable de Dori

Carte web interactive des ouvrages d'eau potable de la commune de Dori (province du Séno, Burkina Faso), réalisée principalement à partir des données d'inventaire 2025.

**Voir la carte en ligne :** https://sawadogorasmane.github.io/carte-interactive-des-ouvrages-d-eau-de-Dori/

## Contenu de la carte

| Couche | Nombre | Description |
|---|---|---|
| Points d'eau | 388 | 239 forages et 149 bornes-fontaines, symbolisés par type |
| Localités | 39 | Villages et quartiers de la commune |
| Commune de Dori | 1 | Limite communale |

En cliquant sur un ouvrage, on affiche sa fiche : village, type de pompe, statut, usage (communautaire, école, santé, administration), état de fonctionnement, année de réalisation, etc.

## Fonctionnalités

- **Recherche** d'une localité ou d'un village, avec zoom automatique sur le lieu trouvé
- **État des ouvrages** : nombre de fonctionnels, en panne et non renseignés, taux de fonctionnement ; un clic sur une ligne filtre la carte
- Choix du fond de carte : imagerie satellite Esri (par défaut), fond clair Esri, OpenStreetMap
- Affichage / masquage des couches avec légende
- Géolocalisation de l'utilisateur, outil de mesure de distances et de surfaces, échelle, bouton « emprise complète »

## Sources des données

INOH 2025 et ONEA.

## Utilisation en local

La carte est autonome : il suffit de télécharger le dépôt et d'ouvrir `index.html` dans un navigateur. Aucun serveur ni logiciel supplémentaire n'est nécessaire (une connexion internet reste utile pour les fonds de carte).

## Structure

```
.
├── index.html   # Page de la carte
├── data/        # Couches géographiques (GeoJSON au format .js)
├── legend/      # Symboles de la légende
├── css/ js/     # Styles et bibliothèques (Leaflet et extensions)
└── webfonts/    # Polices d'icônes
```

## Réalisation

Carte conçue avec **QGIS** et exportée en carte web avec l'extension **qgis2web** (bibliothèque **Leaflet**), publiée via GitHub Pages.

**Auteur :** SAWADOGO Rasmané
