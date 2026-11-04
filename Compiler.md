c2d_to_nc est écrit en Rust (édition 2024). Il faut Rust 1.95 ou plus récent et, sous Windows, les outils de compilation MSVC (Visual Studio Build Tools).

```
git clone https://github.com/FeBeSoft/c2d_to_nc.git
cd c2d_to_nc
cargo build --release      # target\release\c2d_to_nc.exe
cargo test
cargo clippy --all-targets -- -D warnings
```

## Organisation

| Dossier | Contenu |
|---|---|
| `apps/c2d_to_nc` | L'application (egui) : interface, tuiles, thèmes. |
| `crates/ext/c2d` | Lecture des projets `.c2d`. |
| `crates/ext/cam` | Calcul des trajectoires et écriture du G-code. |
| `crates/core` | Géométrie de base, contrat d'extension. |

Chaque envoi sur GitHub est vérifié automatiquement (formatage, clippy, tests) ; chaque étiquette `v…` construit l'exécutable et prépare la Release.

Licence GPL-3.0-or-later.

<details>
<summary><strong>🇬🇧 English — Building</strong></summary>

c2d_to_nc is written in Rust (2024 edition). You need Rust 1.95 or newer and, on Windows, the MSVC build tools (Visual Studio Build Tools).

```
git clone https://github.com/FeBeSoft/c2d_to_nc.git
cd c2d_to_nc
cargo build --release      # target\release\c2d_to_nc.exe
cargo test
cargo clippy --all-targets -- -D warnings
```

## Layout

| Folder | Content |
|---|---|
| `apps/c2d_to_nc` | The application (egui): interface, tiles, themes. |
| `crates/ext/c2d` | Reading `.c2d` projects. |
| `crates/ext/cam` | Toolpath computation and G-code writing. |
| `crates/core` | Base geometry, extension contract. |

Every push to GitHub is checked automatically (formatting, clippy, tests); every `v…` tag builds the executable and prepares the Release.

GPL-3.0-or-later license.

</details>
