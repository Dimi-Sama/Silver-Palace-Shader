# Changelog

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
