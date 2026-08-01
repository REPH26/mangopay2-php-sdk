# 🧰 Mon Atelier — Inventaire d'outillage

Application web **100 % autonome** (un seul fichier HTML, aucun serveur, aucune
installation) pour inventorier, ranger et retrouver tous ses outils et son
matériel de bricolage : plomberie, menuiserie, découpe, perçage,
électroportatif, accessoires…

## Utilisation

1. Ouvrir `index.html` dans n'importe quel navigateur (téléphone, tablette, PC).
2. Sur téléphone : **Ajouter à l'écran d'accueil** pour l'utiliser comme une appli.

C'est tout. Les données sont stockées **localement dans le navigateur**
(IndexedDB) — l'application fonctionne hors-ligne, rien ne part sur internet.

## Fonctionnalités

- **Emplacements hiérarchiques illimités** : pièce → placard/étagère → boîte
  (ex. `Cave 1 › Étagère métal › Boîte 3`), avec vue du contenu de chaque
  emplacement.
- **Fiche outil** : nom, catégorie (16 catégories bricolage prédéfinies),
  marque/modèle, quantité, emplacement + champ « précision » (tiroir, boîte
  rouge…), notes, **photo** (prise directement avec l'appareil photo du
  téléphone, compressée automatiquement).
- **Identification par IA** 🤖 : prends une photo de l'outil, touche
  « Identifier avec l'IA », et le nom, la catégorie, la marque et une
  description sont remplis automatiquement (vision via l'API Claude
  d'Anthropic, avec un indicateur de confiance).
- **Recherche instantanée** insensible aux accents, qui cherche dans le nom,
  la marque, les notes, la catégorie **et le chemin d'emplacement**.
- **Filtres** par catégorie et par emplacement (incluant les sous-emplacements).
- **Statistiques** : nombre d'outils, d'emplacements, outils non rangés…
- **Export / import JSON** : sauvegarde complète (photos incluses) pour ne
  rien perdre ou transférer l'inventaire sur un autre appareil.
- Interface mobile d'abord, thème clair/sombre automatique.

## Activer l'identification par IA

1. Créer une clé API sur [console.anthropic.com](https://console.anthropic.com)
   (compte Anthropic requis, facturation à l'usage — environ 1 centime par
   photo analysée avec le modèle recommandé).
2. Dans l'app, onglet **⚙️ Plus → Identification par IA** : coller la clé,
   choisir le modèle (Claude Opus 5 recommandé pour la précision, Claude
   Haiku 4.5 pour l'économie), enregistrer.
3. Dans l'onglet **➕ Ajouter** : prendre la photo puis toucher
   **🤖 Identifier l'outil avec l'IA**. Les champs déjà remplis à la main ne
   sont jamais écrasés.

La clé est stockée uniquement dans le navigateur de l'appareil (elle n'est
**pas** incluse dans les exports JSON). Les photos analysées sont envoyées à
l'API Anthropic uniquement au moment où tu touches le bouton — le reste de
l'application fonctionne toujours 100 % hors-ligne.

## Conseils de rangement

- Numérote tes boîtes et caisses (B1, B2…) et indique le numéro dans le champ
  « Précision » — retrouver un outil devient immédiat.
- Exporte une sauvegarde JSON de temps en temps (onglet ⚙️ Plus) et range-la
  dans ton cloud (Dropbox, Drive…).
- Pour partager l'inventaire entre plusieurs appareils : exporter sur l'un,
  importer sur l'autre.

## Limites connues

- Les données sont propres à **chaque navigateur/appareil** : pas de
  synchronisation automatique (utiliser l'export/import).
- Vider les données de navigation du site efface l'inventaire → penser aux
  exports réguliers.
