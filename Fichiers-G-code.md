## Noms des fichiers

| Option | Fichiers écrits |
|---|---|
| Un fichier par parcours (par défaut) | `Projet - 1 - T302 - VCarve 1.nc`, `Projet - 2 - T102 - Drilling Toolpath 1.nc`, `Projet - 3 - T102 - Cutout 1.nc`… dans l'ordre d'usinage. |
| Fichier unique (M0) | `Projet.nc` |
| Aperçu SVG (par défaut) | `Projet - apercu.svg`, un `.svg` du même nom que chaque `.nc` (s'il y en a plusieurs) et `Projet - zones de bridage.svg` |

Le numéro donne l'ordre d'usinage. Avec un fichier par parcours, quand un fichier suit un autre fait avec le même outil, son en-tête dit « Meme outil que le fichier precedent : ne rien demonter, ne pas refaire le zero ». Chaque fichier redémarre la broche et revient en X0 Y0 à la fin : on peut le lancer seul, le relancer, ou s'arrêter entre deux pour vérifier ou brider.

## Format

- Grbl 1.1 standard, compatible grblHAL : Candle, Universal G-Code Sender, LaserGRBL, Carbide Motion…
- Millimètres (`G21`), coordonnées absolues (`G90`), avance en mm/min (`G94`), plan XY (`G17`).
- **ASCII strict** : Grbl prend certains octets accentués pour des commandes temps réel, même dans un commentaire. Les accents des commentaires sont donc retirés, comme les signes `!`, `~` et `?`, que Grbl prend aussi pour des ordres. Aucune ligne de commentaire ne dépasse 70 caractères.
- Les arcs sont écrits en petits segments droits (pas de `G2` / `G3`), comme le fait Carbide Create.

## Déroulement d'un fichier

1. En-tête en commentaires : projet, numéro du fichier, outil, dimensions du brut, rappel du zéro (ou « même outil »).
2. Montée à la hauteur de sécurité (la hauteur de retrait du projet, entre 2 et 50 mm).
3. Mise en rotation de la broche (`M3 S…`), puis 2 secondes d'attente au premier démarrage.
4. Usinage : approche rapide jusqu'à 1 mm au-dessus du brut, plongée à la vitesse de plongée, puis passes à la vitesse d'avance.
5. Fin : montée à la hauteur de sécurité, arrêt de la broche (`M5`), retour au-dessus de X0 Y0, fin de programme (`M2`).

Dans un fichier unique, chaque changement d'outil arrête la broche, revient au-dessus de X0 Y0 et met la machine en pause (`M0`). À la reprise, l'outil remonte d'abord à la hauteur de sécurité, avant tout déplacement en X ou en Y. Les avertissements du projet sont recopiés dans le G-code, en commentaires `ATTENTION`, au début de l'opération concernée.

## Aperçu SVG

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/parcours.png" alt="Aperçu SVG des parcours recalculés" width="560">

Le brut en beige, une couleur par opération, le dessin en gris et les déplacements rapides en pointillés. Chaque fichier a aussi son propre aperçu. Ils s'ouvrent dans n'importe quel navigateur.

<details>
<summary><strong>🇬🇧 English - G-code files</strong></summary>

## File names

| Option | Files written |
|---|---|
| One file per toolpath (default) | `Project - 1 - T302 - VCarve 1.nc`, `Project - 2 - T102 - Drilling Toolpath 1.nc`, `Project - 3 - T102 - Cutout 1.nc`… in machining order. |
| Single file (M0) | `Project.nc` |
| SVG preview (default) | `Project - apercu.svg`, one `.svg` named like each `.nc` (when there are several) and `Project - zones de bridage.svg` |

The number gives the machining order. With one file per toolpath, when a file follows another one made with the same tool, its header says "Meme outil que le fichier precedent: ne rien demonter, ne pas refaire le zero" (same tool as the previous file: change nothing, do not redo the zero). Each file restarts the spindle and returns to X0 Y0 at the end: it can be run alone, run again, or you can stop between two files to check or clamp.

## Format

- Standard Grbl 1.1, grblHAL-compatible: Candle, Universal G-Code Sender, LaserGRBL, Carbide Motion…
- Millimetres (`G21`), absolute coordinates (`G90`), feed in mm/min (`G94`), XY plane (`G17`).
- **Strict ASCII**: Grbl treats some accented bytes as real-time commands, even inside a comment. Accents in comments are therefore removed, and so are `!`, `~` and `?`, which Grbl also takes as commands. No comment line is longer than 70 characters.
- Arcs are written as small straight segments (no `G2` / `G3`), as Carbide Create does.

## What a file does

1. Header comments: project, file number, tool, stock size, zero reminder (or "same tool").
2. Rise to safe height (the project's retract height, between 2 and 50 mm).
3. Spindle start (`M3 S…`), then a 2-second wait on first start.
4. Machining: rapid approach down to 1 mm above the stock, plunge at plunge rate, then passes at feed rate.
5. End: rise to safe height, spindle stop (`M5`), return above X0 Y0, end of program (`M2`).

In a single file, each tool change stops the spindle, returns above X0 Y0 and pauses the machine (`M0`). On resume, the tool first rises to safe height, before any X or Y move. Project warnings are copied into the G-code, as `ATTENTION` comments, at the start of the relevant operation.

## SVG preview

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/parcours.png" alt="SVG preview of the recomputed toolpaths" width="560">

Stock in beige, one color per operation, the design in grey and rapid moves as dashed lines. Each file also has its own preview. They open in any browser.

</details>
