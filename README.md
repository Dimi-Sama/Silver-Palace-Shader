# Silver Palace Shader · V14

<p align="center"><img src="images/ashley.gif" width="340" alt="Ashley animée avec le shader"></p>

Bibliothèque autonome de matériaux pour **Blender EEVEE**, testée avec Blender 5.3.1. Elle contient 11 matériaux et 29 groupes de nœuds. Aucun plugin, personnage ou script Python n’est nécessaire pour ouvrir les matériaux. Les textures de ton personnage sont à brancher manuellement.

![Trois poses d'Ashley](images/ashley_poses.jpg)

![Visage et cheveux de près](images/ashley_visage.jpg)

*Rendus EEVEE de la V14 sur un personnage complet : rig, contours, éclairage et textures du jeu. Rien de tout ça n'est inclus ici.*

## Quoi de neuf

- **Cheveux** : le groupe est découpé en modules (`SP Hair Lobe`, `SP Hair Opacity`, `SP Hair Menu Lights`, `SP Hair Debug`). 22 % de nœuds en moins à calculer, même rendu.
- **Menton** : la marche d'ombre visible par en dessous a disparu.
- **Nœuds rangés** : des cadres de couleur, des titres et des entrées regroupées en panneaux.

![Le groupe SP Hair](images/nodes_cheveux.png)

Le détail est dans le [changelog](CHANGELOG.md).

## Premier essai

1. Télécharge [Silver_Palace_Shader.blend](Silver_Palace_Shader.blend). Le fichier est une bibliothèque. Sa scène vide est volontaire.
2. Dans ton projet Blender, passe sur EEVEE. Utilise **File → Append** (Fichier → Ajouter), ouvre le fichier, puis **Material**. Sélectionne les matériaux voulus en une fois pour partager les réglages.
3. Sur un objet, choisis **SP 01 Fabric** dans la liste des matériaux. Dans le Shader Editor, modifie **Base Color** ou branche la sortie Color de ta texture de couleur en sRGB. Active Material Preview ou Rendered.
4. Sélectionne le bloc vert **SP Settings** et appuie sur **Tab**. Modifie **Hour** de 16 à 23 pour passer à la nuit. Reviens au matériau avec le chemin de navigation de l’éditeur. Les nœuds de réglage sont partagés entre les matériaux du même import.

## Matériaux

| Matériau | Entrées principales |
|---|---|
| 01 Fabric et 02 Metal | Base Color et MRA. Dans MRA, le rouge pilote le métal, le vert la rugosité et le bleu l’occlusion. |
| 03 Skin | Peau du corps, masque MRA et Wet Mask. |
| 04 Face | Couleur, SDF et SDF Flipped. Pour les exports SP, utilise UV1 et sa version miroir en X pour ces deux cartes. Le blush utilise UV0. |
| 05 Hair et 06 Fringe | Couleur, Alpha et Aniso Mask avec des coordonnées UV0. Le fondu local de la frange utilise l’attribut SP_Fringe. |
| 07 Iris, 08 Cornea, 09 Iris Ring et 10 Lash Shadow | Quatre couches à affecter aux surfaces correspondantes de l’œil. La cornée utilise Matcap, Matcap Alpha et Emission Tex. |
| 11 Outline | Matériau pour une coque de contour à normales inversées. La géométrie du contour reste à créer. |

Charge les masques de données en **Non-Color**. Sélectionne un groupe puis utilise **Ctrl + H** pour révéler les prises masquées. Tu peux aussi importer directement un groupe via **File → Append → NodeTree**.

## Retrouver le métal du jeu

La texture de reflet du jeu n'est pas distribuée. Une image neutre la remplace, donc les métaux n'ont pas exactement l'aspect des images ci-dessus. Pour le retrouver avec ton propre export de Silver Palace :

1. Sélectionne le groupe **SP Master Shader** du matériau et appuie sur **Tab**, puis fais de même sur **SP Metal**.
2. Dans le nœud **Metal Matcap**, ouvre `T_Matcap_26.png` et garde l'espace colorimétrique **sRGB**.

Le changement s'applique à tous les matériaux du même import.

## Où modifier quoi

| Pour changer | Ouvrir |
|---|---|
| La forme de tous les reflets de cheveux | `SP Hair Lobe` |
| Un seul reflet de cheveux | `SP Hair`, cadre « Highlight Lobes » |
| La transparence des mèches | `SP Hair Opacity` |
| L'ombre sous le menton | `SP Chin Shadow` |
| Le bord entre ombre et lumière | `SP Lighting` |
| Le blush | `SP Blush` |
| La pluie | `SP Wet Surface` |
| Les couleurs selon l'heure | `SP Atmosphere` |
| La couleur finale de tous les matériaux | `SP Color Response` |

## Réglages et limites

- **Hour** règle la palette de 0 à 24 heures. **Rig Light Dir** règle la direction sur les matériaux. Par défaut, **Cast Shadows** vaut 0 pour fonctionner sans le soleil du rig. Pour les ombres portées, ajoute une lumière de scène, active Scene Lights et ajuste Cast Shadows et Shadow Ref.
- **Rain**, **Residual Wetness** et **Drops** règlent la pluie et les surfaces humides. Les gouttes utilisent les coordonnées de l’objet et peuvent glisser sur un maillage déformé.
- **Blush**, **Blush Size**, **Blush Nose** et **Blush Color** pilotent les joues et le nez. La position des joues est générique et dépend des UV.
- **Eye Reflection** règle le reflet mobile. **Eye Catchlights** règle les éclats peints.
- Les masques SP_Neck et SP_Fringe sont facultatifs. Sans eux, le raccord de cou et le fondu local restent inactifs. L'option qui coupe l'ombre des cheveux sur le visage dépend des lumières du rig et n'est donc pas incluse. Il n’y a ni import automatique, ni panneau Character Settings, ni génération de rig dans cette bibliothèque.

## Crédits et licence

Distribué sous [GNU GPL v3](LICENSE) ou ultérieure. Voir les [crédits et la provenance des éléments](CREDITS.md) et le [changelog](CHANGELOG.md). Projet de fans, sans lien avec Silver Studio ou Elementa.
