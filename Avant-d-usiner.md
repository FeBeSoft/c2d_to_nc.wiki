> [!WARNING]
> c2d_to_nc est une version de test. Un G-code faux peut casser un outil, abîmer une pièce ou la machine. Simulez toujours avant d'usiner.

## Le zéro machine

- **X0 Y0** : coin avant gauche du brut.
- **Z0** : dessus du brut. Les profondeurs sont négatives, vers le bas.
- Si le zéro Z du projet Carbide Create n'est pas sur le dessus, un avertissement le signale : le G-code suppose quand même le zéro sur le dessus.

## Changements d'outil

- **Un fichier par outil** : montez l'outil indiqué dans le nom du fichier, refaites le zéro (au moins Z), puis lancez le fichier.
- **Fichier unique** : à chaque `M0`, la machine s'arrête au-dessus de X0 Y0 et la broche est coupée. Changez l'outil, **refaites le zéro Z**, puis reprenez : la broche redémarre d'elle-même (`M3`, puis 2 secondes d'attente).

## Simuler

- Ouvrez le `.nc` dans un simulateur : Candle (aperçu intégré), NC Viewer (ncviewer.com) ou Camotics.
- Vérifiez les dimensions, les profondeurs et la position par rapport au brut.
- L'aperçu SVG permet un premier contrôle rapide, mais ne remplace pas une simulation.

## Brider les pièces

Les attaches ne sont pas encore reproduites. Si la découpe traverse le brut, les pièces deviennent libres à la dernière passe : vissez-les sur le martyr, utilisez du ruban adhésif double face ou une table à dépression.

<details>
<summary><strong>🇬🇧 English — Before machining</strong></summary>

> [!WARNING]
> c2d_to_nc is a test release. Wrong G-code can break a tool, damage a part or the machine. Always simulate before machining.

## Machine zero

- **X0 Y0**: front left corner of the stock.
- **Z0**: top of the stock. Depths are negative, going down.
- If the Carbide Create project's Z zero isn't on top, a warning says so: the G-code still assumes zero on top.

## Tool changes

- **One file per tool**: mount the tool named in the file name, set zero again (at least Z), then run the file.
- **Single file**: at each `M0`, the machine stops above X0 Y0 with the spindle off. Change the tool, **set Z zero again**, then resume: the spindle restarts on its own (`M3`, then a 2-second wait).

## Simulate

- Open the `.nc` in a simulator: Candle (built-in preview), NC Viewer (ncviewer.com) or Camotics.
- Check sizes, depths and position relative to the stock.
- The SVG preview gives a quick first check, but doesn't replace a simulation.

## Clamp the parts

Tabs aren't reproduced yet. If the cutout goes through the stock, parts come loose on the last pass: screw them to the spoilboard, use double-sided tape or a vacuum table.

</details>
