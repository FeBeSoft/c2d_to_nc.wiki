Chaque tuile a un état, signalé par sa couleur et sa pastille :

| État | Signification |
|---|---|
| ✓ vert | Tout va bien. |
| ! orange | Avertissement : l'export est possible, mais lisez le détail. |
| ✕ rouge | Manquant ou erreur. Une erreur bloque l'export ; un manque (comme l'absence d'attaches) non. |
| – gris | Rien de ce type dans le projet. |

## Les huit tuiles

| Tuile | Ce qui est vérifié |
|---|---|
| Brut | Dimensions du brut présentes ; zéro Z sur le dessus du brut. |
| Dessin | Formes réellement usinées par un parcours actif. Les formes hors parcours sont signalées mais n'empêchent rien. |
| Gravure V | Parcours V-carve : textes et traits gravés, profondeur. Toujours orange : le V-carve est approché. |
| Perçage | Trous, profondeur, débourrage ; trous plus larges que l'outil. |
| Poche | Poches et lamages ; poches trop étroites pour l'outil. |
| Découpe | Pièces découpées, profondeur, nombre de passes. |
| Attaches | Si la découpe traverse le brut sans attaches, les pièces seront libres en fin de découpe. |
| Outils | Outils utilisés, diamètre, vitesses d'avance, de plongée et de rotation. |

## Erreurs qui bloquent l'export

- Aucun parcours dans le projet.
- Diamètre d'outil nul.
- Vitesse d'avance ou de plongée nulle.
- Profondeur de fin inférieure ou égale à la profondeur de départ.

## Avertissements fréquents

- Parcours désactivé dans Carbide Create : ignoré.
- Rotation de broche non renseignée : pas de commande `M3`.
- Le parcours descend plus d'1 mm sous le brut (martyr).
- Une seule passe plus profonde que le diamètre de l'outil.
- Type de parcours pas encore géré : ignoré.

<details>
<summary><strong>🇬🇧 English — Checks</strong></summary>

Each tile has a state, shown by its color and badge:

| State | Meaning |
|---|---|
| ✓ green | All good. |
| ! orange | Warning: export is possible, but read the detail. |
| ✕ red | Missing or error. An error blocks export; a missing item (such as no tabs) doesn't. |
| – grey | Nothing of this kind in the project. |

## The eight tiles

| Tile | What is checked |
|---|---|
| Stock | Stock size present; Z zero on top of the stock. |
| Design | Shapes actually machined by an active toolpath. Shapes outside toolpaths are listed but don't block anything. |
| V-carve | V-carve toolpaths: engraved text and lines, depth. Always orange: V-carve is approximated. |
| Drilling | Holes, depth, peck drilling; holes wider than the tool. |
| Pocket | Pockets and counterbores; pockets too narrow for the tool. |
| Cutout | Cut parts, depth, number of passes. |
| Tabs | If the cutout goes through the stock without tabs, parts will come loose at the end. |
| Tools | Tools used, diameter, feed, plunge and spindle speeds. |

## Errors that block export

- No toolpath in the project.
- Zero tool diameter.
- Zero feed or plunge rate.
- End depth lower than or equal to the start depth.

## Common warnings

- Toolpath disabled in Carbide Create: ignored.
- Spindle speed not set: no `M3` command.
- The toolpath goes more than 1 mm below the stock (spoilboard).
- A single pass deeper than the tool diameter.
- Toolpath type not supported yet: ignored.

</details>
