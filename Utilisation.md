## 1. Ouvrir un projet

Trois façons : glisser le fichier `.c2d` dans la fenêtre, le déposer sur l'icône du programme, ou cliquer sur **Ouvrir…**. Le nom du fichier et son dossier s'affichent dans la zone de dépôt.

Le fichier `.c2d` est seulement lu : il n'est jamais modifié.

## 2. Lire le projet

Sous le nom du projet, des pastilles résument : dimensions du brut, machine choisie dans Carbide Create, durée estimée, et « G-code CC ignoré » (voir [Parcours pris en charge](Parcours-pris-en-charge)).

Viennent ensuite les huit tuiles de vérification. Passez la souris sur une tuile pour voir le détail : chaque parcours, sa profondeur, son outil, et les avertissements. Elles sont décrites dans [Les vérifications](Verifications).

## 3. Choisir la sortie

- **Un fichier par parcours** (coché par défaut) : un `.nc` pour le perçage, un pour la découpe, etc. Quand deux fichiers se suivent avec le même outil, le second l'indique : ne rien démonter, ne pas refaire le zéro.
- **Décoché : un fichier par outil**. Chaque fichier se lance après avoir monté l'outil et fait le zéro.
- **Fichier unique (M0)** : un seul fichier, avec une pause à chaque changement d'outil.
- **Aperçu SVG** (coché par défaut) : ajoute les images des trajectoires et le schéma des zones de bridage, à ouvrir dans un navigateur.

La carte **Sortie** montre les noms des fichiers qui seront écrits, l'outil de chacun et sa durée estimée. Survolez une ligne pour voir le détail, cliquez dessus pour afficher son analyse.

## 4. Vérifier l'analyse

Sous le bouton d'export, la carte **Analyse avant export** a un onglet par fichier `.nc` et un onglet **Zones de bridage**. Tout est relu dans le G-code qui sera écrit : voir [Analyse et zones de bridage](Analyse-et-bridage).

## 5. Exporter

Cliquez sur **Exporter les .nc**. Les fichiers sont écrits dans le dossier du projet ; la barre d'état confirme combien. Le bouton dossier, à droite, ouvre ce dossier dans l'Explorateur.

> [!WARNING]
> Un export écrase les fichiers `.nc` et `.svg` de même nom déjà présents dans le dossier.

Si une tuile est rouge à cause d'une erreur bloquante (aucun parcours, vitesse nulle…), le bouton d'export est grisé et la barre d'état indique la raison.

## Thème

Le bouton soleil / lune en haut à droite bascule entre les thèmes sombre et clair.

<details>
<summary><strong>🇬🇧 English - Usage</strong></summary>

## 1. Open a project

Three ways: drag the `.c2d` file into the window, drop it on the program icon, or click **Open…**. The file name and folder appear in the drop zone.

The `.c2d` file is only read: it is never modified.

## 2. Read the project

Under the project name, badges sum up: stock size, machine selected in Carbide Create, estimated time, and "CC G-code ignored" (see [Supported toolpaths](Parcours-pris-en-charge)).

Then come the eight check tiles. Hover a tile to see the detail: each toolpath, its depth, its tool, and the warnings. They are described in [Checks](Verifications).

## 3. Choose the output

- **One file per toolpath** (on by default): one `.nc` for the drilling, one for the cutout, and so on. When two files in a row use the same tool, the second one says so: change nothing, do not redo the zero.
- **Unchecked: one file per tool**. Run each file after mounting the tool and setting zero.
- **Single file (M0)**: one file, with a pause at each tool change.
- **SVG preview** (on by default): adds pictures of the toolpaths and the clamping zones diagram, to open in a browser.

The **Output** card shows the names of the files to be written, each one's tool and estimated time. Hover a line for details, click it to show its analysis.

## 4. Check the analysis

Below the export button, the **Analysis before export** card has one tab per `.nc` file and a **Clamping zones** tab. Everything is read back from the G-code that will be written: see [Analysis and clamping zones](Analyse-et-bridage).

## 5. Export

Click **Export .nc files**. The files are written in the project's folder; the status bar confirms how many. The folder button on the right opens that folder in Explorer.

> [!WARNING]
> Exporting overwrites `.nc` and `.svg` files with the same name already in the folder.

If a tile is red because of a blocking error (no toolpath, zero feed…), the export button is greyed out and the status bar gives the reason.

## Theme

The sun / moon button at the top right switches between dark and light themes.

</details>
