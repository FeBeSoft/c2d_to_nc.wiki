**c2d_to_nc** ouvre un projet Carbide Create (`.c2d`), vérifie son contenu d'un coup d'œil et écrit un G-code Grbl 1.1 prêt à usiner, à côté du projet. Cette documentation explique comment l'installer, lire les vérifications, choisir les options de sortie et préparer la machine.

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/sombre.png" alt="Fenêtre de c2d_to_nc avec un projet chargé" width="560">

## Par où commencer ?

- [Installation](Installation) : télécharger et lancer le programme.
- [Utilisation](Utilisation) : ouvrir un projet, vérifier, exporter.
- [Les vérifications](Verifications) : ce que signifie chaque tuile.
- [Fichiers G-code](Fichiers-G-code) : ce qui est écrit, et comment.
- [Analyse et zones de bridage](Analyse-et-bridage) : relire chaque fichier et savoir où brider.
- [Parcours pris en charge](Parcours-pris-en-charge) : ce qui est recalculé, et les limites.
- [Avant d'usiner](Avant-d-usiner) : zéro machine, changements d'outil, simulation.
- [Dépannage](Depannage) : questions fréquentes.
- [Compiler](Compiler) : construire le programme depuis les sources.
- [Versions](Versions) : nouveautés de chaque version.

> [!WARNING]
> Vérifiez toujours le G-code dans un simulateur avant d'usiner. La 1.0.0 est la version finale : c2d_to_nc n'évoluera normalement plus, [MakerCraft](https://makercraft.fe-be.fr) ouvre directement les projets `.c2d`.

Outil indépendant, non affilié à Carbide 3D LLC. Carbide Create, Carbide Motion et Shapeoko sont des marques de Carbide 3D LLC.

<details>
<summary><strong>🇬🇧 English - Home</strong></summary>

**c2d_to_nc** opens a Carbide Create project (`.c2d`), checks its content at a glance and writes ready-to-run Grbl 1.1 G-code next to the project. This documentation explains how to install it, read the checks, choose output options and prepare the machine.

<img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/screenshots/sombre.png" alt="c2d_to_nc window with a project loaded" width="560">

## Where to start?

- [Installation](Installation): download and run the program.
- [Usage](Utilisation): open a project, check, export.
- [Checks](Verifications): what each tile means.
- [G-code files](Fichiers-G-code): what is written, and how.
- [Analysis and clamping zones](Analyse-et-bridage): read back each file and know where to clamp.
- [Supported toolpaths](Parcours-pris-en-charge): what is recomputed, and the limits.
- [Before machining](Avant-d-usiner): machine zero, tool changes, simulation.
- [Troubleshooting](Depannage): frequent questions.
- [Building](Compiler): build the program from source.
- [Releases](Versions): what's new in each version.

> [!WARNING]
> Always check the G-code in a simulator before machining. 1.0.0 is the final version: c2d_to_nc is not expected to evolve further, [MakerCraft](https://makercraft.fe-be.fr) opens `.c2d` projects directly.

Independent tool, not affiliated with Carbide 3D LLC. Carbide Create, Carbide Motion and Shapeoko are trademarks of Carbide 3D LLC.

</details>
