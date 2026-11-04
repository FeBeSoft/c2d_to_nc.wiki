## « … n'est pas un projet Carbide Create (.c2d) »

Le fichier déposé n'a pas l'extension `.c2d`. Seuls les projets Carbide Create sont lus, pas les exports SVG ou DXF.

## Le bouton d'export est grisé

Une erreur bloquante est présente : la barre d'état en donne la raison, et la tuile concernée est rouge. Corrigez le réglage dans Carbide Create, enregistrez, puis rouvrez le projet.

## Un parcours n'apparaît pas dans le G-code

- Il est désactivé dans Carbide Create.
- Ses formes ne sont pas sur les calques choisis pour ce parcours.
- Son type n'est pas encore pris en charge (voir [Parcours pris en charge](Parcours-pris-en-charge)).
- Survolez les tuiles : un avertissement indique la raison.

## La durée réelle est différente

La durée affichée est une estimation, sans les changements d'outil ni les accélérations de la machine.

## Signaler un problème

Ouvrez un ticket sur [GitHub](https://github.com/FeBeSoft/c2d_to_nc/issues) ou écrivez à c2dtonc@fe-be.fr. Joignez si possible le projet `.c2d` et une capture de la fenêtre.

<details>
<summary><strong>🇬🇧 English - Troubleshooting</strong></summary>

## "… is not a Carbide Create project (.c2d)"

The dropped file doesn't have the `.c2d` extension. Only Carbide Create projects are read, not SVG or DXF exports.

## The export button is greyed out

A blocking error is present: the status bar gives the reason, and the relevant tile is red. Fix the setting in Carbide Create, save, then reopen the project.

## A toolpath is missing from the G-code

- It is disabled in Carbide Create.
- Its shapes aren't on the layers selected for that toolpath.
- Its type isn't supported yet (see [Supported toolpaths](Parcours-pris-en-charge)).
- Hover the tiles: a warning gives the reason.

## The real time is different

The displayed time is an estimate, without tool changes or machine accelerations.

## Report a problem

Open an issue on [GitHub](https://github.com/FeBeSoft/c2d_to_nc/issues) or email c2dtonc@fe-be.fr. If possible, attach the `.c2d` project and a screenshot of the window.

</details>
