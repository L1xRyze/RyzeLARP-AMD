# RyzeLARP-AMD

*[Français plus bas](#français)*

**RyzeLARP-AMD** is my own distribution of LARP for AMD Radeon cards. It is built on
[LARP AMD](https://github.com/iceboerg00/larp-amd) by iceboerg00, on the original fix of
[gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723), and on fixes from the LARP
community (larpcity/larp, Darp, vodka-rdna and others). Every author keeps the credit for their work:
see [CREDITS.md](CREDITS.md). — L1xRyze

> RyzeLARP-AMD is an independent project. It is not affiliated with or endorsed by AMD, Microsoft, the game's
> developer or publisher, or the LARP and LARP AMD teams: please report problems with this distribution
> [here](https://github.com/L1xRyze/RyzeLARP-AMD/issues), not upstream. It contains no game files: you need
> your own copy of the game.

**Current version: v1.1.0.** Tested on one PC (AMD Radeon RX 9060 XT 16 GB). Other cards, drivers and
settings may behave and perform differently.

| Resource | Description |
|---|---|
| [Latest release](https://github.com/L1xRyze/RyzeLARP-AMD/releases/latest) | `RyzeLARP-AMD-v1.1.0-FULL.zip` and `RyzeLARP-AMD-v1.1.0-UPDATE.zip`, with their SHA-256 |
| [BUILD.txt](BUILD.txt) | Source commit, compiler, SHA-256, every file changed (English and French) |
| [CREDITS.md](CREDITS.md) | The 79 changes of v1.1.0, with author and origin of each |
| [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) | Third-party components and their licenses (`licenses` folder) |
| [sources](sources) | The complete source change, to apply on `iceboerg00/larp-amd` commit `f074d77` |
| [LICENSE](LICENSE) | GNU GPL version 3 (the project is GPL-3.0-or-later) |
| [Older releases](https://github.com/L1xRyze/RyzeLARP-AMD/releases) | v1.0.3 and v1.0.1 stay available |

---

## What v1.1.0 brings

v1.1.0 keeps the RDNA 4 crash fix of v1.0.x (`amdxc64.dll+0x861b9f` while pipelines are built) and adds 78
further changes on top of LARP AMD 4.5.1, most of them stability fixes, listed one by one in
[CREDITS.md](CREDITS.md):

- **Frame generation and presentation:** a dedicated high-priority present queue, AMD FSR frame generation on
  an async compute queue, a choice of frame pacing (`fg_pace_made`; this package uses `off`), and textures
  kept alive until the copies that read them have run (no more use after release). A frame-generation wait that
  times out is no longer taken as done.
- **GPU hang guards:** ray-tracing loops capped at 4,095 steps, clamped indirect dispatches of the ray-traced
  lighting, no ray-tracing dispatch over structures nothing has built, dispatches cut to D3D12's limit of
  65,535 groups, bounded shader loops (`LARP_LOOP_EXIT`), and a guard around the driver's pipeline creation
  (`LARP_COMPILER_GUARD`).
- **Memory and resources:** descriptor slots of released textures made null, fences kept alive while a queue
  waits on them, read-back races fixed, writes into read-only pages of the game's memory made through the
  kernel instead of crashing, and range checks against overflows (sparse buffers, rectangles, byte views,
  volume copies).
- **Shaders:** heap index kinds kept across optimizer folds (the follow-up of the RDNA 4 fix), instruction
  fixes (16-bit interpolation, VOP1/VOP3 lengths, signed overflow flags, ray-query minimum distance), and two
  more pixel programs in AMD's safer-form list after device removals reported by players.
- **Other:** a save that cannot be read is no longer lost when the old save layout is moved, audio (XMA) fix,
  the display kept on for the whole run, the chosen swap-chain size kept with a larger HUD plane, better
  device-removed reports.

---

## Tested configuration and results

| | |
|---|---|
| PC | AMD Radeon RX 9060 XT 16 GB, AMD Ryzen 7 7800X3D, 32 GB DDR5, Windows 11 Pro build 26300 |
| Driver | AMD Adrenalin 32.0.32029.2010 |
| Settings | 2560x1440, FSR upscaling, FSR frame generation 2x (F10), `fg_pace_made = off`, `xess_fg = off`, `gpu_debug = off` |

- **One session of 2 h 07 min**, closed normally: no `device removed`, no crash, no error line in `play.log`.
- **Frame generation pacing:** 0.30% of the intervals between shown frames under 8 ms, 0.15% over 25 ms
  (479,385 intervals). With the earlier default pacing (`fg_pace_made = default`) in a previous build of mine,
  about half of them were under 8 ms (frames shown in pairs).
- **Frame rate in that session:** about 34 game frames a second on average and a median of 64 shown frames a
  second with frame generation. These numbers depend on the scene, the settings and the PC.
- **Rust tests:** 397 passed, 0 failed, 21 ignored.

Not tested: other AMD cards (RX 9070 / 9070 XT, RX 7000, RX 6000), NVIDIA and Intel cards, other drivers,
other resolutions, the Series S mode, Intel XeSS frame generation, Linux / Wine, sessions longer than about
two hours.

---

## New installation (FULL)

1. Download `RyzeLARP-AMD-v1.1.0-FULL.zip` from the [latest release](https://github.com/L1xRyze/RyzeLARP-AMD/releases/latest)
   and check its SHA-256 against the release notes: `Get-FileHash .\RyzeLARP-AMD-v1.1.0-FULL.zip -Algorithm SHA256`.
   Do not use **Code → Download ZIP**.
2. Extract it where you want the distribution to live, for example `D:\Games`: it makes a folder
   `RyzeLARP-AMD-v1.1.0`.
3. Optional, to keep your saves from another installation: before the first start, **copy** (do not move) its
   `data` folder into `RyzeLARP-AMD-v1.1.0`.
4. Run `configure.cmd` and select the game folder containing `game_scarlett_master.exe`.
5. Run `launcher.cmd`, or start directly with `series-x.cmd` / `series-s.cmd`.

Keep the whole package together. Do not mix files from different LARP packages.

## Update from v1.0.3 or v1.0.1 (UPDATE)

`RyzeLARP-AMD-v1.1.0-UPDATE.zip` holds only the files that change. It contains no `options.ini`,
`bindings.ini`, `game-dir.txt`, `launcher.ini`, `data`, `cache` or `logs`, so your saves, caches and settings
are never overwritten. It is made for an installation of RyzeLARP-AMD v1.0.3 or v1.0.1 (the packages
`larp-amd-4.5.1-rdna4-fix-v1.0.3.zip` and `-v1.0.1.zip`). For anything else, use FULL.

1. Close the game and the launcher.
2. For a rollback later, in the installation folder: copy your `bin` folder to `bin-backup`, `launcher.cmd`
   to `launcher.cmd.backup` and `BUILD.txt` to `BUILD.txt.backup`.
3. Extract `RyzeLARP-AMD-v1.1.0-UPDATE.zip` **into your installation folder** (the one that contains
   `launcher.cmd` and `bin`), and accept to replace the files. In PowerShell:

   ```powershell
   Expand-Archive -Path .\RyzeLARP-AMD-v1.1.0-UPDATE.zip -DestinationPath 'D:\path\to\your\installation' -Force
   ```

4. Check the executable (next section).
5. Your `options.ini` is kept as it is. To use the settings v1.1.0 was tested with, set `xess_fg = off` and add
   the line `fg_pace_made = off`. Coming from v1.0.1, also set `gpu_debug = off` (on costs about 13% of the
   frame rate on the tested card).

## Check the executable

```powershell
Get-FileHash .\bin\larp.exe -Algorithm SHA256
```

Expected:

```text
E56FB0F908256A480D5CB0D5BB18E65769CF5F3F1CBA00B8FB674B56E35A0582
```

## First launch

The shader translator changed, so the first start after an installation or an update translates the game's
shaders again, and the AMD driver builds its pipelines again; the driver also does this whenever `larp.exe`
sits in a new folder. On the tested PC, with earlier builds, this took about 25 minutes for everything
(24 min 43 s measured) and about 10 minutes when only the driver rebuilt its pipelines. The game may stay on its start screen meanwhile: let it run. Later starts take seconds.
You do not need to delete the cache.

## Rollback

- **After an update:** close the game, delete `bin`, rename `bin-backup` to `bin`, and put back
  `launcher.cmd.backup` as `launcher.cmd` and `BUILD.txt.backup` as `BUILD.txt`. The documentation files the
  update added (`README.md`, `CREDITS.md`, `THIRD-PARTY-NOTICES.txt`, `SHA256SUMS.txt`, `licenses`, `sources`)
  do not affect the game; delete them if you like. Without a backup: extract `bin\larp.exe`, `bin\launch.ps1`,
  `bin\launcher.ps1`, `launcher.cmd`, `BUILD.txt` and `bin\shader-replace` from the v1.0.3 package (still in the
  [releases](https://github.com/L1xRyze/RyzeLARP-AMD/releases/tag/v1.0.3)) over your installation. Saves,
  settings and caches stay as they are; the next start translates the shaders again.
- **After a FULL installation:** keep using your previous installation folder. Copy back any save of the new
  folder's `data` you want to keep before you delete it.

---

## Fast self-diagnosis

| What you see | What it means |
|---|---|
| `0xc0000005 at amdxc64.dll+0x861b9f` | The RDNA 4 crash fixed since v1.0.x. If it appears, check the SHA-256 of `bin\larp.exe`: another executable ran. |
| Very long first start | Normal once after an installation or update: see [First launch](#first-launch). |
| `host GPU: … has not finished after 2 s; still waiting` in `logs\play.log` | v1.1.0 waits for the card instead of going on after 2 s. If the game stays frozen after it, please report it with the log. |
| `device removed` / `device hung` (`0x887A0005`, `0x887A0006`) | Set `gpu_debug = on` (launcher → Troubleshooting → GPU crash data: On), make the crash happen again, then **Zip logs for a report**: only then does `play.log` name the shader. |
| Frame generation does nothing and F10 mentions Intel XeSS | `xess_fg` is not `off` in `options.ini` and the upscaler is not FSR. Set `xess_fg = off`, or pick **FSR** as upscaler. |
| Crashes in a different place each time (`SDL3.dll`, `larp.exe`, a blue screen) | Probably not a translation problem: check the PC's stability (BIOS defaults without XMP/EXPO or overclock, `compile_threads = 4` in `options.ini`) and report it with the logs. |

## Known limits

- Tested on one PC only; performance and stability can differ with other cards, drivers and settings.
- Frame generation is paced with `fg_pace_made = off` in this package, the pacing of v1.0.3. The other choice,
  `default`, waits until the card has finished each generated frame; in a previous build of mine it showed about
  half of the frames in pairs.
- When the card hangs without Windows removing the device, the present waits instead of giving up after
  2 s (see the self-diagnosis table).
- This distribution does not fix every `device removed` or DXGI error: please report them with logs.

## Reporting bugs

Open an [issue](https://github.com/L1xRyze/RyzeLARP-AMD/issues) with: GPU model, driver version, CPU, Windows
version, the SHA-256 of `bin\larp.exe`, `data\7952987A\crashes.log` and `logs\play.log` (the launcher's
**Zip logs for a report** gathers them; `play.log` is written anew at every start), and for a GPU crash, logs
made with `gpu_debug = on`.

## Source, building and license

`bin\larp.exe` is built from [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) commit `f074d77`
(tag `v2026.12.06-amd-4.5.1`) plus [the source change of v1.1.0](sources/RyzeLARP-AMD-v1.1.0-on-larp-amd-f074d77.diff):

```powershell
git clone https://github.com/iceboerg00/larp-amd
cd larp-amd
git checkout f074d77
git apply path\to\RyzeLARP-AMD-v1.1.0-on-larp-amd-f074d77.diff
cargo build --release -p larp --locked
```

Rust 1.98.1 and MSVC on Windows x64. The project is GPL-3.0-or-later ([LICENSE](LICENSE)). Third-party
components keep their own licenses: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Credits

- [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd): LARP AMD, the base of this distribution.
- [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723): the original DXIL optimizer fix.
- [larpcity/larp](https://github.com/larpcity/larp), [Darp](https://github.com/Zackpaul15/Darp) (Zackpaul15),
  [vodka-rdna](https://github.com/VGLALALA/vodka-rdna) (VGLALALA), [larp-amd-mix](https://github.com/unluckiestly/larp-amd-mix)
  (unluckiestly) and all the authors listed in [CREDITS.md](CREDITS.md).
- **L1xRyze**: RyzeLARP-AMD, integration of the changes, builds, packaging and tests.

---

## Français

**RyzeLARP-AMD** est ma propre distribution de LARP pour les cartes AMD Radeon. Elle est construite sur
[LARP AMD](https://github.com/iceboerg00/larp-amd) d'iceboerg00, sur le correctif d'origine de
[gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723) et sur des corrections de la
communauté LARP (larpcity/larp, Darp, vodka-rdna et d'autres). Chaque auteur garde le crédit de son travail :
voir [CREDITS.md](CREDITS.md). — L1xRyze

> RyzeLARP-AMD est un projet indépendant, sans lien avec AMD, Microsoft, le développeur ou l'éditeur du jeu, ni
> avec les équipes de LARP et de LARP AMD : signalez les problèmes de cette distribution
> [ici](https://github.com/L1xRyze/RyzeLARP-AMD/issues), pas aux projets d'origine. Elle ne contient aucun
> fichier du jeu : il faut votre propre copie du jeu.

**Version actuelle : v1.1.0.** Testée sur un seul PC (AMD Radeon RX 9060 XT 16 Go). Le comportement et les
performances peuvent varier selon la carte, le pilote et les réglages.

### Ce qu'apporte la v1.1.0

La v1.1.0 garde le correctif RDNA 4 de la v1.0.x (`amdxc64.dll+0x861b9f` pendant la compilation des pipelines)
et ajoute 78 autres changements sur LARP AMD 4.5.1, surtout des corrections de stabilité, détaillés dans
[CREDITS.md](CREDITS.md) :

- **Génération d'images et présentation :**
  - file de présentation dédiée à haute priorité ;
  - génération d'images AMD FSR sur une file de calcul asynchrone ;
  - choix de la cadence des images (`fg_pace_made` ; ce paquet utilise `off`) ;
  - textures gardées en vie jusqu'à la fin des copies qui les lisent ;
  - une attente de la génération d'images qui expire n'est plus prise pour terminée.
- **Protections contre les blocages du GPU :**
  - boucles de ray tracing plafonnées à 4 095 pas ;
  - dispatches indirects de l'éclairage en ray tracing bornés ;
  - aucun dispatch de ray tracing sur des structures jamais construites ;
  - dispatches limités à 65 535 groupes ;
  - boucles des shaders bornées ;
  - garde autour de la création des pipelines par le pilote.
- **Mémoire et ressources :**
  - emplacements de descripteurs des textures libérées mis à zéro ;
  - fences gardées en vie pendant les attentes ;
  - courses des relectures corrigées ;
  - écritures dans les pages en lecture seule de la mémoire du jeu faites par le noyau au lieu de planter ;
  - contrôles de débordement.
- **Shaders :**
  - types d'index de tas conservés à travers les replis de l'optimiseur (suite du correctif RDNA 4) ;
  - corrections d'instructions ;
  - deux programmes de pixels de plus dans la forme sûre d'AMD.
- **Divers :**
  - une sauvegarde illisible n'est plus perdue lors du déplacement de l'ancien format ;
  - correction audio (XMA) ;
  - écran maintenu allumé pendant la partie ;
  - taille de la swap chain conservée ;
  - meilleurs rapports de « device removed ».

### Configuration testée et résultats

**Machine et réglages :**
- RX 9060 XT 16 Go, Ryzen 7 7800X3D, 32 Go de DDR5, Windows 11 Pro build 26300 ;
- pilote AMD 32.0.32029.2010 ;
- 2560x1440, mise à l'échelle FSR, génération d'images FSR 2x ;
- `fg_pace_made = off`, `xess_fg = off`, `gpu_debug = off`.

**Résultats :**
- **Une partie de 2 h 07**, fermée normalement :
  - aucun `device removed` ;
  - aucun plantage ;
  - aucune ligne d'erreur dans `play.log`.
- **Cadence de la génération d'images :**
  - 0,30 % des intervalles entre images affichées sous 8 ms ;
  - 0,15 % au-dessus de 25 ms ;
  - avec l'ancienne cadence par défaut, dans une de mes versions précédentes, environ la moitié était sous 8 ms (images par paires).
- **Images par seconde :** environ 34 images du jeu par seconde en moyenne, et une médiane de 64 images affichées par seconde avec la génération d'images. Ces chiffres dépendent de la scène, des réglages et du PC.
- **Tests Rust :** 397 réussis, 0 échec, 21 ignorés.

**Non testé :**
- les autres cartes AMD, NVIDIA et Intel ;
- les autres pilotes et définitions ;
- le mode Series S ;
- la génération d'images Intel XeSS ;
- Linux / Wine ;
- les parties de plus de deux heures environ.

### Nouvelle installation (FULL)

1. Téléchargez `RyzeLARP-AMD-v1.1.0-FULL.zip` depuis la [dernière release](https://github.com/L1xRyze/RyzeLARP-AMD/releases/latest).
   - Vérifiez son SHA-256 avec celui des notes de version.
   - N'utilisez pas **Code → Download ZIP**.
2. Extrayez-le à l'endroit voulu : cela crée un dossier `RyzeLARP-AMD-v1.1.0`.
3. Facultatif : pour reprendre les sauvegardes d'une autre installation, **copiez** (sans déplacer) son dossier `data` dans `RyzeLARP-AMD-v1.1.0`, avant le premier lancement.
4. Lancez `configure.cmd` et choisissez le dossier du jeu, celui qui contient `game_scarlett_master.exe`.
5. Lancez `launcher.cmd`, ou `series-x.cmd` / `series-s.cmd`.

### Mise à jour depuis la v1.0.3 ou la v1.0.1 (UPDATE)

`RyzeLARP-AMD-v1.1.0-UPDATE.zip` ne contient que les fichiers qui changent.
- Il ne contient ni `options.ini`, ni `bindings.ini`, ni `game-dir.txt`, ni `launcher.ini`, ni `data`, `cache` ou `logs` : vos sauvegardes, caches et réglages ne sont jamais écrasés.
- Il est prévu pour une installation RyzeLARP-AMD v1.0.3 ou v1.0.1. Pour tout le reste, utilisez FULL.

1. Fermez le jeu et le launcher.
2. Pour pouvoir revenir en arrière, dans le dossier d'installation :
   - copiez `bin` en `bin-backup` ;
   - copiez `launcher.cmd` en `launcher.cmd.backup` ;
   - copiez `BUILD.txt` en `BUILD.txt.backup`.
3. Extrayez `RyzeLARP-AMD-v1.1.0-UPDATE.zip` **dans le dossier d'installation** (celui qui contient `launcher.cmd` et `bin`), et acceptez de remplacer les fichiers. Vous pouvez aussi utiliser la commande `Expand-Archive … -Force` ci-dessus.
4. Vérifiez l'exécutable : `Get-FileHash .\bin\larp.exe -Algorithm SHA256` doit donner `E56FB0F908256A480D5CB0D5BB18E65769CF5F3F1CBA00B8FB674B56E35A0582`.
5. Votre `options.ini` est conservé tel quel. Pour reprendre les réglages testés :
   - mettez `xess_fg = off` ;
   - ajoutez la ligne `fg_pace_made = off` ;
   - si vous venez de la v1.0.1, mettez aussi `gpu_debug = off`.

### Premier lancement

Le traducteur de shaders a changé : au premier lancement après une installation ou une mise à jour, les shaders du jeu sont retraduits et le pilote AMD reconstruit ses pipelines.
- Le pilote les reconstruit aussi chaque fois que `larp.exe` est dans un nouveau dossier.
- Durée sur le PC testé, avec des versions précédentes : environ 25 minutes pour tout (24 min 43 s mesurées), environ 10 minutes quand seul le pilote reconstruit ses pipelines.
- Le jeu peut rester sur son écran de démarrage pendant ce temps : laissez-le tourner.
- Les lancements suivants prennent quelques secondes. Inutile d'effacer le cache.

### Retour arrière

- **Après une mise à jour :**
  1. Fermez le jeu.
  2. Supprimez `bin`, puis renommez `bin-backup` en `bin`.
  3. Remettez `launcher.cmd.backup` à la place de `launcher.cmd`, et `BUILD.txt.backup` à la place de `BUILD.txt`.

  Les fichiers de documentation ajoutés par la mise à jour (`README.md`, `CREDITS.md`, `THIRD-PARTY-NOTICES.txt`, `SHA256SUMS.txt`, `licenses`, `sources`) sont sans effet sur le jeu : vous pouvez les supprimer.

  Sans copie de secours : extrayez du paquet v1.0.3 (toujours dans les [releases](https://github.com/L1xRyze/RyzeLARP-AMD/releases/tag/v1.0.3)) les fichiers `bin\larp.exe`, `bin\launch.ps1`, `bin\launcher.ps1`, `launcher.cmd`, `BUILD.txt` et le dossier `bin\shader-replace`, par-dessus votre installation. Sauvegardes, réglages et caches restent en place ; le lancement suivant retraduit les shaders.
- **Après une installation FULL :** continuez avec votre ancien dossier d'installation. Avant de supprimer le nouveau dossier, récupérez dans son `data` les sauvegardes que vous voulez garder.

### Limites connues

- Testé sur un seul PC : les performances et la stabilité peuvent varier selon la carte, le pilote et les réglages.
- La génération d'images est cadencée avec `fg_pace_made = off` dans ce paquet, la cadence de la v1.0.3. L'autre choix, `default`, attend que la carte ait fini chaque image générée ; dans une de mes versions précédentes, il affichait environ la moitié des images par paires.
- Si la carte se bloque sans que Windows retire le périphérique, la présentation attend au lieu d'abandonner après 2 s. Le message `has not finished after 2 s; still waiting` apparaît alors dans `play.log` : signalez-le avec le journal.
- Cette distribution ne corrige pas tous les `device removed` ni toutes les erreurs DXGI : signalez-les avec les journaux, réalisés avec `gpu_debug = on`.

### Sources, compilation, licence et crédits

- **Compilation :** voir la section anglaise [Source, building and license](#source-building-and-license) et [BUILD.txt](BUILD.txt).
- **Licence :** GPL-3.0-or-later ([LICENSE](LICENSE)). Les composants tiers gardent leur propre licence : [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
- **Crédits :** iceboerg00 (LARP AMD), gamingwithhomie (correctif d'origine #1723), larpcity/larp, Zackpaul15 (Darp), VGLALALA (vodka-rdna), unluckiestly (larp-amd-mix) et tous les auteurs de [CREDITS.md](CREDITS.md). **L1xRyze** : RyzeLARP-AMD, intégration, compilation, paquet et tests.
