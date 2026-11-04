Le G-code que Carbide Create range dans le projet est chiffré : c2d_to_nc ne l'utilise pas et ne cherche pas à le lire. Il reprend le dessin, les outils et les réglages de chaque parcours, et **recalcule les trajectoires** lui-même.

| Parcours | Prise en charge |
|---|---|
| Découpe (contour) | Oui : extérieur ou intérieur selon l'imbrication des formes (option « inverser » respectée), sur le trait pour les formes ouvertes, passes successives, sens avalant ou opposition. |
| Poche | Oui : anneaux concentriques avec le recouvrement du projet, surépaisseur respectée. |
| Perçage | Oui : plongée au centre de chaque cercle, avec débourrage si réglé. |
| V-carve | Approché : gravure sur le trait, à profondeur fixe. Pas de V à profondeur variable. |
| V-carve avancé | Traité comme le V-carve. |
| Attaches (tabs) | Non reproduites : un avertissement invite à brider les pièces. |
| Autres types | Ignorés, avec un avertissement. |

## Pas encore pris en charge

- Attaches, rampes de plongée.
- V-carve à profondeur variable.
- Parcours 3D (ébauche, finition).
- Arcs `G2` / `G3`.

## Cas particuliers

- Un contour plus petit que l'outil est ignoré, avec un avertissement.
- Une poche trop étroite pour l'outil (avec la surépaisseur) est ignorée, avec un avertissement.
- Un trou plus large que l'outil est percé au centre seulement : prévoyez une poche ou un contour si vous voulez le diamètre complet.
- Seules les formes placées sur les calques d'un parcours actif sont usinées.

<details>
<summary><strong>🇬🇧 English — Supported toolpaths</strong></summary>

The G-code Carbide Create stores in the project is encrypted: c2d_to_nc doesn't use it and doesn't try to read it. It reads the design, tools and settings of each toolpath, and **recomputes the toolpaths** itself.

| Toolpath | Support |
|---|---|
| Cutout (profile) | Yes: outside or inside depending on shape nesting ("flip" option respected), on the line for open shapes, multiple passes, climb or conventional. |
| Pocket | Yes: concentric rings with the project's stepover, stock to leave respected. |
| Drilling | Yes: plunge at the centre of each circle, with peck drilling if set. |
| V-carve | Approximated: engraving on the line, at fixed depth. No variable-depth V. |
| Advanced V-carve | Handled like V-carve. |
| Tabs | Not reproduced: a warning reminds you to clamp the parts. |
| Other types | Ignored, with a warning. |

## Not supported yet

- Tabs, ramp plunges.
- Variable-depth V-carve.
- 3D toolpaths (roughing, finishing).
- `G2` / `G3` arcs.

## Special cases

- A contour smaller than the tool is ignored, with a warning.
- A pocket too narrow for the tool (with stock to leave) is ignored, with a warning.
- A hole wider than the tool is drilled at the centre only: use a pocket or profile for the full diameter.
- Only shapes on the layers of an active toolpath are machined.

</details>
