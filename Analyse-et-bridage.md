Avant l'export, la carte **Analyse avant export** relit chaque fichier `.nc` tel qu'il sera écrit, ligne par ligne. Ce qui s'affiche est donc exactement ce que la machine recevra.

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/analyse.png" alt="Onglet d'analyse d'un fichier .nc" width="560">

## Un onglet par fichier

- **Outil** et consigne : monter l'outil et faire le zéro, ou « même outil : ne rien démonter ».
- **Zone usinée** : de X mini à X maxi et de Y mini à Y maxi, diamètre de l'outil compris.
- **Profondeur max**, comparée à l'épaisseur du brut.
- **Broche, avances** de coupe et de plongée, **hauteur de sécurité**.
- **Longueurs** usinées et en rapide, **durée estimée** (sans les accélérations : la vraie durée est un peu plus longue).
- **Parcours** : nombre de trous, de contours ou de zones, profondeur de chaque passe.
- **Vue de dessus** du fichier : usinages en trait plein, rapides en pointillés.

## Les alertes

| Alerte | Pourquoi |
|---|---|
| Découpe pile à l'épaisseur du brut | Si le brut n'est pas parfaitement plan ou si le zéro est un peu haut, une peau reste sous la pièce. Prévoir 0,1 à 0,2 mm de plus dans Carbide Create. |
| Aucune attache | Les pièces sont libres à la dernière passe : les maintenir (vis, ruban, brides). |
| Plongée verticale sans rampe | Découpes et poches plongent droit dans la matière : garder une vitesse de plongée prudente. |
| La fraise sort du brut | Vérifier que rien (bride, vis, table) ne se trouve sur ce passage. |

## Zones de bridage

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/bridage.png" alt="Onglet des zones de bridage : dessus, face et côté" width="560">

Cet onglet montre où placer les brides, sur tout le travail (tous les fichiers), avec le rayon de chaque outil et une marge de 2 mm autour des usinages.

- **Vert** : l'outil ne passe jamais au-dessus. Toute bride convient.
- **Orange** : l'outil y passe seulement en rapide, à la hauteur de sécurité. Bride basse seulement.
- **Rouge** : l'outil usine ou descend (marge comprise). Rien ne doit s'y trouver.

Sous la vue de dessus (XY), la vue de face (XZ) et la vue de côté (YZ) montrent l'épaisseur du brut, les profondeurs usinées, la hauteur de sécurité et la **hauteur maximale des brides** : hauteur de sécurité moins 2 mm, au-dessus du brut.

Les **emplacements proposés** sont les plus grands rectangles libres d'au moins 8 × 8 mm sur le brut, numérotés. Ceux sur la chute passent en premier ; ceux sur une pièce le disent (une vis ou une bride y tient la pièce jusqu'au bout) ; ceux en pointillés sont survolés en rapide (bride basse).

> [!TIP]
> Le même schéma est écrit dans `Projet - zones de bridage.svg` quand l'aperçu SVG est coché : il s'imprime pour l'avoir près de la machine.

<details>
<summary><strong>🇬🇧 English - Analysis and clamping zones</strong></summary>

Before export, the **Analysis before export** card reads back each `.nc` file as it will be written, line by line. What is shown is exactly what the machine will receive.

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/analyse.png" alt="Analysis tab of a .nc file" width="560">

## One tab per file

- **Tool** and instruction: mount the tool and set zero, or "same tool: change nothing".
- **Machined area**: from min to max X and Y, tool diameter included.
- **Max depth**, compared with the stock thickness.
- **Spindle, cutting and plunge feeds**, **safe height**.
- **Lengths** cut and in rapid moves, **estimated time** (without accelerations: the real time is a little longer).
- **Toolpaths**: number of holes, contours or zones, depth of each pass.
- **Top view** of the file: cuts as solid lines, rapids as dashed lines.

## Alerts

| Alert | Why |
|---|---|
| Cutout exactly at stock thickness | If the stock is not perfectly flat or the zero is a little high, a skin remains under the part. Add 0.1 to 0.2 mm in Carbide Create. |
| No tabs | Parts are free on the last pass: hold them (screws, tape, clamps). |
| Vertical plunge without ramp | Cutouts and pockets plunge straight into the material: keep a careful plunge rate. |
| The bit goes outside the stock | Check that nothing (clamp, screw, table) is in the way. |

## Clamping zones

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/bridage.png" alt="Clamping zones tab: top, front and side views" width="560">

This tab shows where to put clamps, for the whole job (all files), with each tool's radius and a 2 mm margin around the cuts.

- **Green**: the tool never passes over it. Any clamp fits.
- **Orange**: the tool only passes over in rapid moves, at safe height. Low clamps only.
- **Red**: the tool cuts or goes down (margin included). Nothing must be there.

Below the top view (XY), the front view (XZ) and side view (YZ) show the stock thickness, the machined depths, the safe height and the **maximum clamp height**: safe height minus 2 mm, above the stock.

The **suggested spots** are the largest free rectangles of at least 8 × 8 mm on the stock, numbered. Those on the waste come first; those on a part say so (a screw or clamp there holds the part to the end); dashed ones are flown over in rapid moves (low clamp).

> [!TIP]
> The same diagram is written to `Project - zones de bridage.svg` when SVG preview is checked: print it to keep it next to the machine.

</details>
