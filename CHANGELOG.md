# Changelog

## V16 · 2026-12-27

### Added
- `SP 12 Orb` and `SP 13 Flames` materials, animated and procedural.
- Groups for fur, painted lights, energy lines, magic water, burning fluid and burning hair.
- Rain that spreads little by little and runs down the surface.
- **Highlight Tint** input on fabrics and metals: the highlight takes the color of the cloth.
- `SP_Time` object property to animate the effects (see the README).

### Fixed
- Blender 5.3 added a hidden input to the Vector Transform node. The reflections of metals and eyes could be connected to it, so whole pieces of metal jumped from bright to dark when the camera moved.
- Hair tips and fringes that fade to fully transparent are no longer cut off.

### Compatibility
- To update a project, bring in the new materials with **Append**. The old ones stay on V15.

## V15 · 2026-12-23

### Changed
- The fabric, metal, skin, face, hair and eye groups are split into numbered steps, with a line of help in each frame. The main groups went from 111–242 nodes to 27–41.
- New small groups hold the calculations, such as `SP Metal Studio`, `SP Skin Tone`, `SP Iris` and `SP Hair Highlight Color`.
- The metal reflection texture is now in `SP Metal Matcap`, inside `SP Metal`.

### Added
- Tooltips on the inputs of the fabric, metal, skin, face, hair and eye groups.

### Compatibility
- Same look as V14.2, and the inputs of the materials have not changed.
- To update a project, bring in the new materials with **Append**. The old ones stay on V14.2.

## V14.2 · 2026-12-23

### Fixed
- Without Gacha Setup, cast shadows now follow **Rig Light Dir**. They used a fixed direction before, so a character could end up fully in shadow.
- Goo Engine: transparent cut-outs such as lace no longer turn black.

### Compatibility
- The look with Gacha Setup and with the default settings has not changed.
- To update a project, bring in the new materials with **Append**.

## V14.1 · 2026-12-23

### Added
- `Silver_Palace_Shader_Goo_4.4.blend`, a version of the library for Goo Engine 4.4.

### Compatibility
- The materials in the Blender 5.3 file have not changed since V14.

## V14 · 2026-12-23

### Added
- Fix for the shadow under the chin (`SP Chin Shadow`).
- Hair modules: `SP Hair Lobe`, `SP Hair Opacity`, `SP Hair Menu Lights` and `SP Hair Debug`.
- Frames, titles and panels in all the shader's node groups.
- Images and a GIF in the README.

### Changed
- `SP Hair`: 22% fewer nodes to compute, with the same render.
- Documentation is now in English, including the copy inside the .blend file.

### Compatibility
- Group inputs have not changed. Only the area under the chin looks different from V12.4.
- To update a project, bring in the new materials with **Append**. The old ones stay on V12.4.

## V12.4 · 2026-12-22

First standalone version. The node code is the one used by V12.4 in Gacha Setup.

### Added
- 11 EEVEE materials and 23 node groups, marked as assets.
- `SP Settings` group: time of day, rain, shadows, blush and eye reflections, all adjustable without an add-on.
- Neutral image `SP_Neutral_Matcap.png` for metal reflections.

### Differences from V12.4 inside Gacha Setup
- `SP Settings` replaces the drivers linked to the character's controller.
- The neutral image replaces the game's matcap. Metals look different until you load `T_Matcap_26`.
- Raindrops use object coordinates instead of the rest pose. They may slide on a deforming mesh.
- `Cast Shadows` is 0 by default because there is no rig sun.
- Automatic import, the Character Settings panel, the rig and the outline geometry are not included.
