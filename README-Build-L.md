# Femboy Origin Extras — Build L

Build L updates `femboyanim` to `2.3.6` for Minecraft `1.20.1` and Forge `47.4.29`.

## What changed

- Restored the earlier Heart Wand: its 30-piece 3D model, separate 64x64 UV texture, 16x16 inventory sprite, and original hand/GUI transforms are copied byte-for-byte from Build H. The art generator no longer overwrites those files.
- Restored all eight earlier worn armor atlases and removed the custom `0.12F` close-fit armor model. The clothes now use Minecraft's normal armor-layer geometry and keep the newer inventory icons. Origin gates and clothing bonuses are unchanged.
- Kept Build K's plushie empty-hand click animation and server-side Femboy-origin check, the rolling 60-second drink crash counter, single-stack filled cans, legacy-can splitting, and stackable empty cans.
- Rebuilt the optional pixel-art pack from the project's current texture files, removing its duplicate nested asset tree and mismatched wearable icon copies.

## Package files

- `femboyanim-2.3.6.jar` — updated Forge mod.
- `femboy-origin-0.7.0.jar` — unchanged companion origin jar.
- `femboy-anim-2.3.6-source.zip` — complete source project and Gradle wrapper.
- `femboyanim-pixel-art-pack-1.20.1.zip` — optional texture-only resource pack; install under `resourcepacks`, not `mods`.
- `install-build-l.ps1` — backs up replaced matching jars and the previous source project, then installs the mod pair and source into the specified instance.
- `femboyanim-build-l.zip` — combined package.
- `SHA256SUMS.txt` — checksums for the standalone package files.
- `Quality-Review-Build-L.md` — the regression review and verification notes.

## Build

Run this from the source project folder with Java 17:

```powershell
.\gradlew.bat --offline build
```

Build L completed with `BUILD SUCCESSFUL` using Gradle 8.8 and Java `17.0.21.1`. Forge could not retrieve Mojang's asset-index metadata in this environment, but the cached build dependencies were sufficient. The build reports deprecation warnings in existing APIs; it has no test sources.

The source project's `README.md` documents the optional art generator. It deliberately preserves the restored wand UV asset and armor atlases.

## Install

Close Minecraft, extract the package, then run from PowerShell in the extracted folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\install-build-l.ps1
```

Replaced jars are backed up under `mods-backup\Build-L-*`; the previous source folder is backed up under `mod-projects-backup\Build-L-*`.
