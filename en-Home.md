# ![1727243702853](image/1727243702853.png) Welcome to the InnoVault Wiki! ![1727243710531](image/1727243710531.png)

[中文版本](https://github.com/hocha113/InnoVault/wiki/Home)

## What is this project about?

**InnoVault** (version **1.9.89**) is a lightweight **API** dependency mod: a shared library for tModLoader mod development.

Core systems:

| System | Description | Documentation |
|--------|-------------|---------------|
| **Mod Prerequisite Reference** | build.txt setup, DLL reference, and IVaultLoader integration | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference) |
| **VaultLoaden Auto Resource Loading** | Automatically loads textures, sounds, shaders, etc. via attributes | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-VaultLoaden) |
| **PRT Particle System** | Custom particles, blend modes, layered draw | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System) |
| **RenderHandle Pipeline** | Client layered draw and RT post-process; shared base for PRT / Models3D / Actor | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-RenderHandle-Pipeline) |
| **TP Tile Entity System** | Tile processors with net sync and persistence | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-TP-Entity) |
| **UI System** | UIHandle: multi-layer draw and separate logic updates | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI) |
| **SaveContent Save System** | Generic NBT-based data persistence framework | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-SaveContent-Save-System) |
| **Override System** | Item/Player/NPC behavior override (ItemOverride, PlayerOverride, NPCOverride) | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Override-System) |
| **SyncVar Network Sync** | Attribute-based automatic field network synchronization | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-SyncVar-Network-Sync) |
| **Actor Entity System** | Custom entity framework independent of vanilla entities, with multi-layer drawing and network sync | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Actor-Entity-System) |
| **DataModules System** | Generic modular save units; multi-module NBT aggregation (quests, favor, narrative) | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-DataModules-System) |
| **Narrative System** | Declarative dialogue / choices / popups; Policy scheduling and progress store | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Narrative-System) |
| **Models3D System** | OBJ / glTF loading, skinned animation, layered 3D rendering (RenderHandle pipeline) | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Models3D-System) |

## Suggested Reading Order

Read in this order for a guided tour of InnoVault (each page's **Previous | Home | Next** footer matches this chain):

1. [Mod Prerequisite Reference](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference) — build.txt and DLL setup
2. [Basic VaultLoaden](https://github.com/hocha113/InnoVault/wiki/en-Basic-VaultLoaden) — auto resource loading
3. [Basic PRT System](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System) — particle effects
4. [RenderHandle Pipeline](https://github.com/hocha113/InnoVault/wiki/en-RenderHandle-Pipeline) — layered draw and post-process
5. [Basic TP Entity](https://github.com/hocha113/InnoVault/wiki/en-Basic-TP-Entity) — tile processors
6. [Basic UI](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI) — UIHandle framework
7. [SaveContent Save System](https://github.com/hocha113/InnoVault/wiki/en-SaveContent-Save-System) — NBT persistence
8. [Override System](https://github.com/hocha113/InnoVault/wiki/en-Override-System) — item/player/NPC overrides
9. [SyncVar Network Sync](https://github.com/hocha113/InnoVault/wiki/en-SyncVar-Network-Sync) — field network sync
10. [Actor Entity System](https://github.com/hocha113/InnoVault/wiki/en-Actor-Entity-System) — custom entities
11. [DataModules System](https://github.com/hocha113/InnoVault/wiki/en-DataModules-System) — modular save units
12. [Narrative System](https://github.com/hocha113/InnoVault/wiki/en-Narrative-System) — dialogue and narrative
13. [Models3D System](https://github.com/hocha113/InnoVault/wiki/en-Models3D-System) — 3D models and animation

**Advanced reading:** RenderHandle, DataModules, Narrative, and Models3D use the「5-min quick start → Level 1/2/3 → API reference → FAQ」layout. For narrative persistence, read DataModules before Narrative. Read RenderHandle before Models3D.

## How to use this mod

Add `modReferences = InnoVault@1.9` in **build.txt** and reference InnoVault.dll. See [Mod Prerequisite Reference](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference) for setup steps.

## Example Mod

See **[InnoVaultExample](https://github.com/hocha113/InnoVaultExample)** for runnable samples of each system.

## Notes

You may use and modify InnoVault source freely; do not embed the source in your mod (violates the open-source license).

If you ship InnoVault.dll without listing it as a dependency, mention **InnoVault** in your mod description.

---

## Navigation

| Previous | Home | Next |
|----------|------|------|
| [Models3D System](https://github.com/hocha113/InnoVault/wiki/en-Models3D-System) | Home | [Mod Prerequisite Reference](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference) |
