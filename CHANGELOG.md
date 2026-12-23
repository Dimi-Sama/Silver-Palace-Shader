# Changelog

## V14 · 2026-12-23

### Ajouté
- Correction de l'ombre sous le menton (`SP Chin Shadow`).
- Modules de cheveux : `SP Hair Lobe`, `SP Hair Opacity`, `SP Hair Menu Lights` et `SP Hair Debug`.
- Cadres, titres et panneaux dans tous les groupes de nœuds du shader.
- Images et GIF dans le README.

### Modifié
- `SP Hair` : 22 % de nœuds en moins à calculer, avec le même rendu.

### Compatibilité
- Les entrées des groupes n'ont pas changé. Seul le dessous du menton est différent de la V12.4.
- Pour mettre à jour un projet, importe les nouveaux matériaux avec **Append**. Les anciens restent en V12.4.

## V12.4 · 2026-12-22

Première version autonome. Le code des nœuds est celui de la V12.4 utilisée dans Gacha Setup.

### Ajouté
- 11 matériaux EEVEE et 23 groupes de nœuds, marqués comme assets.
- Groupe `SP Settings` : heure, pluie, ombres, blush et reflets des yeux, réglables sans plugin.
- Image neutre `SP_Neutral_Matcap.png` pour les reflets des métaux.

### Différences avec la V12.4 intégrée à Gacha Setup
- Les drivers reliés au contrôleur du personnage sont remplacés par `SP Settings`.
- La matcap du jeu est remplacée par l'image neutre. Les métaux diffèrent tant que tu n'as pas chargé `T_Matcap_26`.
- Les gouttes de pluie utilisent les coordonnées de l'objet et non la pose de repos. Elles peuvent glisser sur un maillage déformé.
- `Cast Shadows` vaut 0 par défaut, car il n'y a pas de soleil de rig.
- Import automatique, panneau Character Settings, rig et géométrie des contours ne sont pas inclus.
