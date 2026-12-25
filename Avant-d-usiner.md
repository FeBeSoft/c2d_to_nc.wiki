> [!WARNING]
> Un G-code faux peut casser un outil, abîmer une pièce ou la machine. Simulez toujours avant d'usiner.

## Le zéro machine

- **X0 Y0** : coin avant gauche du brut. Si vous ajoutez des marges pour brider, prenez le point de départ indiqué sous les zones de bridage.
- **Z0** : dessus du brut. Les profondeurs sont négatives, vers le bas.
- Si le zéro Z du projet Carbide Create n'est pas sur le dessus, un avertissement le signale : le G-code suppose quand même le zéro sur le dessus.

## Changements d'outil

- **Un fichier par parcours** : montez l'outil indiqué dans le nom du fichier, refaites le zéro (au moins Z), puis lancez le fichier. Si l'en-tête dit « meme outil », ne démontez rien et gardez le zéro.
- **Fichier unique** : à chaque `M0`, la machine s'arrête au-dessus de X0 Y0 et la broche est coupée. Changez l'outil, puis reprenez : l'outil remonte et la broche redémarre d'elle-même (`M3`, puis 2 secondes d'attente).
- Le nouvel outil doit avoir **le même zéro Z** que le précédent. Or Grbl refuse les déplacements manuels pendant une pause `M0`, ce qui rend le zéro difficile à refaire. Si vos outils n'ont pas tous la même longueur sortie, gardez un fichier par parcours.

## Simuler

- Ouvrez le `.nc` dans un simulateur : Candle (aperçu intégré), NC Viewer (ncviewer.com) ou Camotics.
- Vérifiez les dimensions, les profondeurs et la position par rapport au brut.
- L'aperçu SVG permet un premier contrôle rapide, mais ne remplace pas une simulation.

## Brider les pièces

Les attaches ne sont pas reproduites. Si la découpe traverse le brut, les pièces deviennent libres à la dernière passe : vissez-les sur le martyr, utilisez du ruban adhésif double face ou une table à dépression.

## Ce que le programme ne vérifie pas

- Dans les découpes et les poches, la fraise plonge droit dans la matière : gardez une vitesse de plongée prudente.
- c2d_to_nc ne connaît ni les courses de votre machine ni la place de vos brides. Il prévient quand la fraise sort du brut, mais il ne bloque pas l'export.

<details>
<summary><strong>🇬🇧 English - Before machining</strong></summary>

> [!WARNING]
> Wrong G-code can break a tool, damage a part or the machine. Always simulate before machining.

## Machine zero

- **X0 Y0**: front left corner of the stock. If you add margins for clamping, use the start point shown below the clamping zones.
- **Z0**: top of the stock. Depths are negative, going down.
- If the Carbide Create project's Z zero isn't on top, a warning says so: the G-code still assumes zero on top.

## Tool changes

- **One file per toolpath**: mount the tool named in the file name, set zero again (at least Z), then run the file. If the header says "meme outil" (same tool), change nothing and keep the zero.
- **Single file**: at each `M0`, the machine stops above X0 Y0 with the spindle off. Change the tool, then resume: the tool rises and the spindle restarts on its own (`M3`, then a 2-second wait).
- The new tool must have **the same Z zero** as the previous one. Grbl refuses manual moves during an `M0` pause, which makes the zero hard to set again. If your tools don't all stick out by the same length, keep one file per toolpath.

## Simulate

- Open the `.nc` in a simulator: Candle (built-in preview), NC Viewer (ncviewer.com) or Camotics.
- Check sizes, depths and position relative to the stock.
- The SVG preview gives a quick first check, but doesn't replace a simulation.

## Clamp the parts

Tabs aren't reproduced. If the cutout goes through the stock, parts come loose on the last pass: screw them to the spoilboard, use double-sided tape or a vacuum table.

## What the program doesn't check

- In cutouts and pockets, the bit plunges straight into the material: keep a careful plunge rate.
- c2d_to_nc knows neither your machine's travel nor where your clamps are. It warns when the bit leaves the stock, but it doesn't block the export.

</details>
