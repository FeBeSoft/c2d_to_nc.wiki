Un clic sur un fichier de la carte **Sortie** affiche son analyse à droite. Elle relit le `.nc` tel qu'il sera écrit, ligne par ligne : ce qui s'affiche est exactement ce que la machine recevra.

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/analyse.png" alt="Analyse d'un fichier .nc" width="560">

## Ce que montre l'analyse

- **Outil** et consigne : monter l'outil et faire le zéro, ou « même outil : ne rien démonter ».
- **Zone usinée** : de X mini à X maxi et de Y mini à Y maxi, diamètre de l'outil compris.
- **Profondeur max**, comparée à l'épaisseur du brut.
- **Broche, avances** de coupe et de plongée, **hauteur de sécurité**.
- **Longueurs** usinées et en rapide, **durée estimée** (sans les accélérations : la vraie durée est un peu plus longue).
- **Parcours** : nombre de trous, de contours ou de zones, profondeur de chaque passe.
- **Vue de dessus** du fichier : usinages en trait plein, rapides en pointillés.
- En décochant **Analyse**, on lit le texte du `.nc` lui-même. **Zones de bridage** ramène au schéma de tout le travail.

## Les alertes

| Alerte | Pourquoi |
|---|---|
| Découpe pile à l'épaisseur du brut | Si le brut n'est pas parfaitement plan ou si le zéro est un peu haut, une peau reste sous la pièce. Prévoir 0,1 à 0,2 mm de plus dans Carbide Create. |
| Aucune attache | Les pièces sont libres à la dernière passe : les maintenir (vis, ruban, brides). |
| Plongée verticale sans rampe | Découpes et poches plongent droit dans la matière : garder une vitesse de plongée prudente. |
| La fraise sort du brut | Vérifier que rien (bride, vis, table) ne se trouve sur ce passage. |

## Zones de bridage

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/bridage.png" alt="Zones de bridage : dimensions, marges et vue de dessus" width="560">

Ce schéma montre où placer les brides, sur tout le travail (tous les fichiers), avec le rayon de chaque outil et une marge de 2 mm autour des usinages.

- **Vert** : l'outil ne passe jamais au-dessus. Toute bride convient.
- **Rouge** : l'outil usine ou passe. Rien ne doit s'y trouver.

Votre plaque est plus grande que le brut du projet ? Saisissez sa **longueur** et sa **largeur**, ou directement les **marges** horizontale et verticale. Le cadenas garde les deux marges égales. Le travail reste centré, et le **point de départ X0 Y0** est donné depuis le coin avant gauche de la plaque. Les fichiers `.nc` ne changent pas.

L'aperçu SVG va plus loin. `Projet - zones de bridage.svg` distingue en jaune les endroits survolés seulement en rapide, où une bride basse convient. Il ajoute la vue de face (XZ), la vue de côté (YZ) et la **hauteur maximale des brides** : hauteur de sécurité moins 2 mm, au-dessus du brut.

Ses **emplacements proposés** sont les plus grands rectangles libres d'au moins 8 × 8 mm sur le brut, numérotés. Ceux sur la chute passent en premier ; ceux sur une pièce le disent (une vis ou une bride y tient la pièce jusqu'au bout) ; ceux en pointillés sont survolés en rapide (bride basse).

> [!TIP]
> Ce SVG est écrit à côté des `.nc` quand « Aperçu SVG » est coché. Il s'imprime, pour l'avoir près de la machine.

<details>
<summary><strong>🇬🇧 English - Analysis and clamping zones</strong></summary>

Click a file in the **Sortie** (Output) card to show its analysis on the right. It reads back the `.nc` as it will be written, line by line: what is shown is exactly what the machine will receive.

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/analyse.png" alt="Analysis of a .nc file" width="560">

## What the analysis shows

- **Tool** and instruction: mount the tool and set zero, or "same tool: change nothing".
- **Machined area**: from min to max X and Y, tool diameter included.
- **Max depth**, compared with the stock thickness.
- **Spindle, cutting and plunge feeds**, **safe height**.
- **Lengths** cut and in rapid moves, **estimated time** (without accelerations: the real time is a little longer).
- **Toolpaths**: number of holes, contours or zones, depth of each pass.
- **Top view** of the file: cuts as solid lines, rapids as dashed lines.
- Switch **Analyse** off to read the `.nc` text itself. **Zones de bridage** goes back to the diagram of the whole job.

## Alerts

| Alert | Why |
|---|---|
| Cutout exactly at stock thickness | If the stock is not perfectly flat or the zero is a little high, a skin remains under the part. Add 0.1 to 0.2 mm in Carbide Create. |
| No tabs | Parts are free on the last pass: hold them (screws, tape, clamps). |
| Vertical plunge without ramp | Cutouts and pockets plunge straight into the material: keep a careful plunge rate. |
| The bit goes outside the stock | Check that nothing (clamp, screw, table) is in the way. |

## Clamping zones

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/bridage.png" alt="Clamping zones: stock size, margins and top view" width="560">

This diagram shows where to put clamps, for the whole job (all files), with each tool's radius and a 2 mm margin around the cuts.

- **Green**: the tool never passes over it. Any clamp fits.
- **Red**: the tool cuts or passes over. Nothing must be there.

Is your board larger than the project's stock? Enter its **length** and **width**, or the horizontal and vertical **margins** directly. The padlock keeps both margins equal. The job stays centred, and the **X0 Y0 start point** is given from the front left corner of the board. The `.nc` files don't change.

The SVG preview goes further. `Project - zones de bridage.svg` shows in yellow the places only flown over in rapid moves, where a low clamp fits. It adds the front view (XZ), the side view (YZ) and the **maximum clamp height**: safe height minus 2 mm, above the stock.

Its **suggested spots** are the largest free rectangles of at least 8 × 8 mm on the stock, numbered. Those on the waste come first; those on a part say so (a screw or clamp there holds the part to the end); dashed ones are flown over in rapid moves (low clamp).

> [!TIP]
> This SVG is written next to the `.nc` files when "Aperçu SVG" is on. Print it to keep it next to the machine.

</details>
