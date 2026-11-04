## 1. Ouvrir un projet

Trois façons : glisser le fichier `.c2d` dans la fenêtre, le déposer sur l'icône du programme, ou cliquer sur **Ouvrir…**. Le nom du fichier et son dossier s'affichent dans la zone de dépôt.

Le fichier `.c2d` est seulement lu : il n'est jamais modifié.

## 2. Lire le projet

Sous le nom du projet, des pastilles résument : dimensions du brut, machine choisie dans Carbide Create, durée estimée, et « G-code CC ignoré » (voir [Parcours pris en charge](Parcours-pris-en-charge)).

Viennent ensuite les huit tuiles de vérification. Passez la souris sur une tuile pour voir le détail : chaque parcours, sa profondeur, son outil, et les avertissements. Elles sont décrites dans [Les vérifications](Verifications).

## 3. Choisir la sortie

- **Par défaut, un fichier par outil** : chaque fichier se lance après avoir monté l'outil et fait le zéro.
- **Fichier unique (M0)** : un seul fichier, avec une pause à chaque changement d'outil.
- **Aperçu SVG** : ajoute une image des trajectoires, à ouvrir dans un navigateur.

La carte **Sortie** montre les noms des fichiers qui seront écrits, l'outil de chacun et sa durée estimée. Survolez une ligne pour voir le nom complet.

## 4. Exporter

Cliquez sur **Exporter les .nc**. Les fichiers sont écrits dans le dossier du projet ; la barre d'état confirme combien. Le bouton dossier, à droite, ouvre ce dossier dans l'Explorateur.

> [!WARNING]
> Un export écrase les fichiers `.nc` de même nom déjà présents dans le dossier.

Si une tuile est rouge à cause d'une erreur bloquante (aucun parcours, vitesse nulle…), le bouton d'export est grisé et la barre d'état indique la raison.

## Thème

Le bouton soleil / lune en haut à droite bascule entre les thèmes sombre et clair.

<details>
<summary><strong>🇬🇧 English — Usage</strong></summary>

## 1. Open a project

Three ways: drag the `.c2d` file into the window, drop it on the program icon, or click **Open…**. The file name and folder appear in the drop zone.

The `.c2d` file is only read: it is never modified.

## 2. Read the project

Under the project name, badges sum up: stock size, machine selected in Carbide Create, estimated time, and "CC G-code ignored" (see [Supported toolpaths](Parcours-pris-en-charge)).

Then come the eight check tiles. Hover a tile to see the detail: each toolpath, its depth, its tool, and the warnings. They are described in [Checks](Verifications).

## 3. Choose the output

- **By default, one file per tool**: run each file after mounting the tool and setting zero.
- **Single file (M0)**: one file, with a pause at each tool change.
- **SVG preview**: adds a picture of the toolpaths, to open in a browser.

The **Output** card shows the names of the files to be written, each one's tool and estimated time. Hover a line to see the full name.

## 4. Export

Click **Export .nc files**. The files are written in the project's folder; the status bar confirms how many. The folder button on the right opens that folder in Explorer.

> [!WARNING]
> Exporting overwrites `.nc` files with the same name already in the folder.

If a tile is red because of a blocking error (no toolpath, zero feed…), the export button is greyed out and the status bar gives the reason.

## Theme

The sun / moon button at the top right switches between dark and light themes.

</details>
