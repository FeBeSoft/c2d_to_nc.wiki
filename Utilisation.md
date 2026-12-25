## 1. Ouvrir un projet

Trois façons : glisser le fichier `.c2d` n'importe où dans la fenêtre, le déposer sur l'icône du programme, ou cliquer sur **Ouvrir…**. La fenêtre se partage alors en deux : le projet et les fichiers à écrire à gauche, les zones de bridage ou l'analyse d'un fichier à droite.

Le fichier `.c2d` est seulement lu : il n'est jamais modifié.

## 2. Lire le projet

Sous le nom du projet, des pastilles résument : dimensions du brut, machine choisie dans Carbide Create, durée estimée, et « G-code CC ignoré » (voir [Parcours pris en charge](Parcours-pris-en-charge)).

Viennent ensuite les huit tuiles de vérification. Passez la souris sur une tuile pour voir le détail : chaque parcours, sa profondeur, son outil, et les avertissements. Elles sont décrites dans [Les vérifications](Verifications).

## 3. Choisir la sortie

- **Un fichier par parcours** (par défaut) : un `.nc` pour le perçage, un pour la découpe, etc. Quand deux fichiers se suivent avec le même outil, le second l'indique : ne rien démonter, ne pas refaire le zéro.
- **Fichier unique (M0)**, une fois coché : un seul fichier, avec une pause à chaque changement d'outil. À lire avant de s'en servir : [Avant d'usiner](Avant-d-usiner).
- **Aperçu SVG** (coché par défaut) : ajoute les images des trajectoires et le schéma des zones de bridage, à ouvrir dans un navigateur.

La carte **Sortie** montre les noms des fichiers qui seront écrits, l'outil de chacun et sa durée estimée. Cliquez sur une ligne pour afficher son analyse à droite, cliquez de nouveau pour revenir aux zones de bridage.

## 4. Vérifier l'analyse

La partie droite montre les **zones de bridage** de tout le travail, puis l'**analyse** du fichier choisi. Tout est relu dans le G-code qui sera écrit : voir [Analyse et zones de bridage](Analyse-et-bridage).

## 5. Exporter

Cliquez sur **Exporter les .nc**, en haut à gauche. Les fichiers sont écrits dans le dossier du projet ; la barre d'état confirme combien. Le bouton dossier, juste à côté, ouvre ce dossier dans l'Explorateur.

> [!WARNING]
> Un export écrase les fichiers `.nc` et `.svg` de même nom déjà présents dans le dossier.

Si une tuile est rouge à cause d'une erreur bloquante (aucun parcours, vitesse nulle…), le bouton d'export est grisé et la barre d'état indique la raison.

## Thème et À propos

Le bouton soleil / lune en haut à droite bascule entre les thèmes sombre et clair. Le « i », à côté, ouvre l'**À propos** : version, auteur, licence, RGPD, sources et contact.

<details>
<summary><strong>🇬🇧 English - Usage</strong></summary>

## 1. Open a project

Three ways: drag the `.c2d` file anywhere into the window, drop it on the program icon, or click **Ouvrir…** (Open; the interface is in French). The window then splits in two: the project and the files to write on the left, the clamping zones or the analysis of one file on the right.

The `.c2d` file is only read: it is never modified.

## 2. Read the project

Under the project name, badges sum up: stock size, machine selected in Carbide Create, estimated time, and "CC G-code ignored" (see [Supported toolpaths](Parcours-pris-en-charge)).

Then come the eight check tiles. Hover a tile to see the detail: each toolpath, its depth, its tool, and the warnings. They are described in [Checks](Verifications).

## 3. Choose the output

- **One file per toolpath** (default): one `.nc` for the drilling, one for the cutout, and so on. When two files in a row use the same tool, the second one says so: change nothing, do not redo the zero.
- **Fichier unique (M0)** (single file), when switched on: one file, with a pause at each tool change. Read [Before machining](Avant-d-usiner) first.
- **SVG preview** (on by default): adds pictures of the toolpaths and the clamping zones diagram, to open in a browser.

The **Sortie** (Output) card shows the names of the files to be written, each one's tool and estimated time. Click a line to show its analysis on the right, click it again to return to the clamping zones.

## 4. Check the analysis

The right side shows the **clamping zones** of the whole job, then the **analysis** of the selected file. Everything is read back from the G-code that will be written: see [Analysis and clamping zones](Analyse-et-bridage).

## 5. Export

Click **Exporter les .nc** (Export) at the top left. The files are written in the project's folder; the status bar confirms how many. The folder button next to it opens that folder in Explorer.

> [!WARNING]
> Exporting overwrites `.nc` and `.svg` files with the same name already in the folder.

If a tile is red because of a blocking error (no toolpath, zero feed…), the export button is greyed out and the status bar gives the reason.

## Theme and About

The sun / moon button at the top right switches between dark and light themes. The "i" next to it opens the **À propos** (About) window: version, author, license, privacy, sources and contact.

</details>
