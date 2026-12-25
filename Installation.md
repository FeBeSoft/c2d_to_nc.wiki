## Configuration

- Windows 10 ou 11, 64 bits.
- Aucune installation, aucun droit administrateur : le programme tient dans un seul fichier.
- Des projets enregistrés avec Carbide Create version 8 (la version 7 devrait fonctionner, mais n'a pas encore été testée).

## Télécharger

1. Téléchargez le zip de la dernière version : [c2d_to_nc pour Windows](https://github.com/FeBeSoft/c2d_to_nc/releases/download/v1.0.0/c2d_to_nc-1.0.0-windows-x64.zip) (toutes les versions : [Releases](https://github.com/FeBeSoft/c2d_to_nc/releases)).
2. Clic droit sur le zip, **Extraire tout…**, puis choisissez un dossier (par exemple `Documents\c2d_to_nc`).
3. Lancez `c2d_to_nc.exe`.

Le zip contient aussi `sample.c2d`, un projet d'exemple pour essayer sans risque, et `sample.png`, son aperçu.

## « Windows a protégé votre ordinateur »

Au premier lancement, Windows SmartScreen peut afficher « éditeur inconnu » : le programme n'est pas signé numériquement, comme beaucoup de logiciels libres. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

> [!TIP]
> Pour vérifier que le zip n'a pas été modifié, comparez son empreinte avec celle affichée sur la page de la version : `Get-FileHash .\c2d_to_nc-1.0.0-windows-x64.zip -Algorithm SHA256` dans PowerShell.

## Raccourci pratique

Glisser un fichier `.c2d` directement sur l'icône de `c2d_to_nc.exe` (ou sur un raccourci du bureau) ouvre le projet dès le lancement.

<details>
<summary><strong>🇬🇧 English - Installation</strong></summary>

## Requirements

- Windows 10 or 11, 64-bit.
- No installer, no administrator rights: the program is a single file.
- Projects saved with Carbide Create version 8 (version 7 should work but hasn't been tested yet).

## Download

1. Download the latest zip: [c2d_to_nc for Windows](https://github.com/FeBeSoft/c2d_to_nc/releases/download/v1.0.0/c2d_to_nc-1.0.0-windows-x64.zip) (all versions: [Releases](https://github.com/FeBeSoft/c2d_to_nc/releases)).
2. Right-click the zip, **Extract All…**, then choose a folder (for example `Documents\c2d_to_nc`).
3. Run `c2d_to_nc.exe`.

The zip also contains `sample.c2d`, a sample project to try safely, and `sample.png`, its preview.

## "Windows protected your PC"

On first launch, Windows SmartScreen may show "unknown publisher": the program isn't digitally signed, like many open-source tools. Click **More info**, then **Run anyway**.

> [!TIP]
> To check the zip wasn't altered, compare its fingerprint with the one shown on the release page: `Get-FileHash .\c2d_to_nc-1.0.0-windows-x64.zip -Algorithm SHA256` in PowerShell.

## Handy shortcut

Dropping a `.c2d` file onto the `c2d_to_nc.exe` icon (or a desktop shortcut) opens the project on launch.

</details>
