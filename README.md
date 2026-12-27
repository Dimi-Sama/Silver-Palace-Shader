# Silver Palace Shader · V16

<p align="center"><img src="images/ashley.gif" width="340" alt="Ashley animated with the shader"></p>

A standalone material library for **Blender EEVEE**, tested with Blender 5.3 and Goo Engine 4.4.3. It contains 13 materials and 59 node groups. You don't need any add-on, character or Python script to open the materials. You connect your own character's textures by hand.

![Alf, Munin and Rosy](images/characters.jpg)

The same settings drive the time of day and the rain on every material:

![Rosy at noon, at sunset, at night and in the rain](images/time_of_day.jpg)

![Three poses of Ashley](images/ashley_poses.jpg)

![Face and hair close-up](images/ashley_face.jpg)

*Still images made with V14, animations below made with V16, on complete characters with rig, outlines, lighting and game textures. None of these are included here.*

## What's new in V16

| Fire | Rain | Orbs |
|:---:|:---:|:---:|
| <img src="images/fire.gif" width="260" alt="Ashley's burning hair and dress"> | <img src="images/rain.gif" width="270" alt="Rain slowly wetting Munin"> | <img src="images/orb.gif" width="260" alt="Glowing orb on Munin's outfit"> |

- **Animated fire and orbs**: two new materials, `SP 12 Orb` and `SP 13 Flames`. They are fully procedural, no texture needed.
- **New rain**: the character gets wet little by little and the water runs down.
- **More effect groups**: fur, painted lights, energy lines, magic water and burning hair, ready to use in your own materials.
- **Metals and eyes fixed**: in recent Blender versions, metals could jump from bright to dark when the camera moved, and eye reflections were wrong.
- **Black fabric stays black**: the new **Highlight Tint** input gives the highlight the color of the cloth.

The numbered steps, small groups and tooltips from V15 are still there. The skin and hair groups:

![The SP Body Skin group](images/skin_nodes.png)

![The SP Hair group](images/hair_nodes.png)

See the [changelog](CHANGELOG.md) for details.

## Recommended: Gacha Setup

I recommend using [Gacha Setup](https://github.com/PaoloESAN/gacha-setup), since I made my shader with it in mind. The add-on takes care of the character import, textures, rig, outlines and lights, which you have to set up by hand with this library.

Use the files here if you want the materials on their own, or for a character you set up yourself.

## Getting started with the library

1. Download the file for your version. It is a library, so its scene is empty on purpose.
   - Blender 5.3: [Silver_Palace_Shader.blend](Silver_Palace_Shader.blend)
   - Goo Engine 4.4: [Silver_Palace_Shader_Goo_4.4.blend](Silver_Palace_Shader_Goo_4.4.blend)
2. In your Blender project, switch to EEVEE. Use **File → Append**, open the file, then **Material**. Select all the materials you want at once so that they share the same settings.
3. On an object, pick **SP 01 Fabric** in the material list. In the Shader Editor, change **Base Color** or connect the Color output of your sRGB colour texture. Turn on Material Preview or Rendered.
4. Select the green **SP Settings** node and press **Tab**. Change **Hour** from 16 to 23 to switch to night, then go back to the material with the editor's breadcrumbs. Materials appended together share these settings.

## Goo Engine

Goo Engine 4.4 can't open files saved in Blender 5.3, so it has its own file with the same materials and settings. The only node change is in the hair, where three Math nodes replace a Vector Math operation that 4.4 doesn't have.

- Use Goo Engine's default **EEVEE**. EEVEE Next also works, but shadows can look grainy.
- If you use a sun with cast shadows, set its cascade **Max Distance** to about 30 m and its **Bias** to 0.1, and set the cascaded shadow size to 4096 in the render settings. With the default values, cast shadows can be missing.
- If the face casts unwanted shadows on itself, turn on **Check Self Shadowing** in the face material settings.

## Materials

| Material | Main inputs |
|---|---|
| 01 Fabric and 02 Metal | Base Color and MRA. In MRA, red is metallic, green is roughness and blue is occlusion. |
| 03 Skin | Body skin, MRA mask and Wet Mask. |
| 04 Face | Colour, SDF and SDF Flipped. For SP exports, use UV1 and its X-mirrored version for these two maps. Blush uses UV0. |
| 05 Hair and 06 Fringe | Colour, Alpha and Aniso Mask with UV0 coordinates. The local fringe fade uses the SP_Fringe attribute. |
| 07 Iris, 08 Cornea, 09 Iris Ring and 10 Lash Shadow | Four layers to assign to the matching eye surfaces. The cornea uses Matcap, Matcap Alpha and Emission Tex. |
| 11 Outline | Material for an inverted-hull outline. You still have to create the outline geometry. |
| 12 Orb | Deep, Light and Edge colors. **Detail** is the pattern size: about 4 for a 1 m sphere, 70 for a small gem. |
| 13 Flames | Flame and Core colors. Made for flat cards: U goes from the hair (0) to the outer edge (1), V from the tip (0) to the root (1). |

Load data masks as **Non-Color**. Select a group and press **Ctrl + H** to reveal hidden sockets. You can also append a single group with **File → Append → NodeTree**.

## Animating the fire, orbs and rain

The effects read the time, in seconds, from a custom property on the object. Without it they show a still image. For each mesh that needs it:

1. In **Object Properties → Custom Properties**, add a property and rename it `SP_Time` (type Float).
2. Click its value, type `#frame/24` and press Enter. Replace 24 with the frame rate of your scene.

Gacha Setup does this for you.

## Getting the in-game metal look

The game's reflection texture is not distributed. A neutral image replaces it, so metals don't look exactly like the images above. To get the original look with your own Silver Palace export:

1. Select the material's **SP Master Shader** group and press **Tab**, then do the same on **SP Metal** and **SP Metal Matcap**.
2. In the **Metal Matcap** node, open `T_Matcap_26.png` and keep the **sRGB** colour space.

The change applies to all materials appended together.

## What to edit

| To change | Open |
|---|---|
| The shape of all hair highlights | `SP Hair Lobe` |
| A single hair highlight | `SP Hair`, "4 · Highlight Bands" frame |
| The color of the hair highlights | `SP Hair Highlight Color` |
| Hair strand transparency | `SP Hair Opacity` |
| The shadow under the chin | `SP Chin Shadow` |
| The edge between light and shadow | `SP Lighting` |
| The skin tone of the face and body | `SP Skin Tone` |
| The iris | `SP Iris` |
| The studio reflected by metals | `SP Metal Studio` |
| Blush | `SP Blush` |
| Rain | `SP Wet Surface` |
| Fire and orbs | `SP Flames`, `SP Burning Hair` and `SP Orb` |
| Fur | `SP Fur` |
| Colours by time of day | `SP Atmosphere` |
| The final colour of every material | `SP Color Response` |

## Settings and limitations

- **Hour** sets the palette from 0 to 24 hours. **Rig Light Dir** sets the light direction on the materials. **Cast Shadows** is 0 by default so that the library works without the rig's sun. For cast shadows, add a light to the scene, turn on Scene Lights, then adjust Cast Shadows and Shadow Ref.
- **Rain**, **Residual Wetness** and **Drops** control rain and wet surfaces. Drops, orbs and flames use object coordinates and may slide on a deforming mesh.
- **Blush**, **Blush Size**, **Blush Nose** and **Blush Color** control the cheeks and nose. Cheek placement is generic and depends on the UVs.
- **Eye Reflection** controls the moving reflection. **Eye Catchlights** controls the painted catchlights.
- The SP_Neck and SP_Fringe masks are optional. Without them, the neck blend and the local fringe fade stay off.
- The option that removes hair shadows from the face relies on the rig lights, so it is not included. This library has no automatic import, Character Settings panel or rig generation.

## Special thanks

Two shader creators inspired me a lot, especially in how a character shader is built and how it works:

- **Kythera**, for the Zenless Zone Zero shader.
- **[JaredNyts](https://github.com/nytsjared)**, for [Gustling Waters](https://github.com/nytsjared/Gustling-Waters) (Wuthering Waves) and the Punishing: Gray Raven shader.

Thank you both!

## Credits and license

Released under the [GNU GPL v3](LICENSE) or later. See the [credits and origin of each element](CREDITS.md) and the [changelog](CHANGELOG.md). This is a fan project, not affiliated with Silver Studio or Elementa.
