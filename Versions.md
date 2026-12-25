## 1.0.0 - 25 décembre 2026 (version finale)

c2d_to_nc n'évoluera normalement plus : [MakerCraft](https://makercraft.fe-be.fr) ouvre directement les projets `.c2d`. Cette version reste téléchargeable et utilisable telle quelle.

- Nouvelle fenêtre en deux parties : le projet et la sortie à gauche, le bridage ou le fichier choisi à droite.
- **Zones de bridage** en deux couleurs (libre, usinage ou passage). On saisit le débit ou les marges, les cotes et le point de départ suivent, sans changer les `.nc`.
- **Un fichier par parcours** par défaut ; le fichier qui suit avec le même outil dit de ne pas refaire le zéro.
- **Analyse avant export** du fichier choisi (zone, profondeurs, avances, durée, alertes, vue de dessus), ou lecture du `.nc` lui-même.
- Aperçu SVG coché par défaut, avec un aperçu par fichier et le schéma des zones de bridage à imprimer.
- **Fichier unique (M0)** : à la reprise après une pause, l'outil remonte avant tout déplacement en X ou en Y. La 0.1.0 ne le faisait pas : n'utilisez plus ses fichiers uniques, exportez-les de nouveau.
- Les signes `!`, `~` et `?`, que Grbl prend pour des ordres, sont retirés des commentaires.
- Fenêtre « À propos » : version, auteur, licence, RGPD, sources et contact.

## 0.1.0 - 4 novembre 2026 (test)

- Première version publique, pour Windows 64 bits.
- Ouverture des projets Carbide Create (`.c2d`) par glisser-déposer ou « Ouvrir… ».
- Huit tuiles de vérification avec détail au survol.
- Découpe, poche, perçage ; V-carve approché.
- Export Grbl 1.1 : un fichier par outil ou fichier unique avec `M0` ; aperçu SVG.
- Thèmes sombre et clair.

Téléchargements et notes détaillées : [Releases](https://github.com/FeBeSoft/c2d_to_nc/releases).

<details>
<summary><strong>🇬🇧 English - Releases</strong></summary>

## 1.0.0 - 25 December 2026 (final version)

c2d_to_nc is not expected to evolve further: [MakerCraft](https://makercraft.fe-be.fr) opens `.c2d` projects directly. This version stays available and works on its own.

- New two-part window: project and output on the left, clamping or the selected file on the right.
- **Clamping zones** in two colours (free, machining or travel). Enter the stock size or the margins, the dimensions and start point follow, and the `.nc` files don't change.
- **One file per toolpath** by default; the next file with the same tool says not to redo the zero.
- **Analysis before export** of the selected file (area, depths, feeds, time, alerts, top view), or the `.nc` text itself.
- SVG preview on by default, with one preview per file and a printable clamping diagram.
- **Single file (M0)**: on resume after a pause, the tool rises before any X or Y move. 0.1.0 didn't do this: stop using its single files and export them again.
- The `!`, `~` and `?` signs, which Grbl takes as commands, are removed from comments.
- About window: version, author, license, privacy, sources and contact.

## 0.1.0 - 4 November 2026 (test)

- First public release, for Windows 64-bit.
- Open Carbide Create projects (`.c2d`) by drag and drop or "Open…".
- Eight check tiles with hover detail.
- Cutout, pocket, drilling; approximated V-carve.
- Grbl 1.1 export: one file per tool or single file with `M0`; SVG preview.
- Dark and light themes.

Downloads and detailed notes: [Releases](https://github.com/FeBeSoft/c2d_to_nc/releases).

</details>
