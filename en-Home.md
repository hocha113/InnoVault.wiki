# ![1727243702853](image/1727243702853.png) Welcome to the InnoVault Wiki! ![1727243710531](image/1727243710531.png)

[中文版本](https://github.com/hocha113/InnoVault/wiki/Home)

## What is this project about?

**InnoVault** (current version **1.9.89**) is a lightweight **API** mod that provides a range of convenient code support for community developers.

It currently includes the following core systems:

| System | Description | Documentation |
|--------|-------------|---------------|
| **Mod Prerequisite Reference** | build.txt setup, DLL reference, and IVaultLoader integration | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference) |
| **VaultLoaden Auto Resource Loading** | Automatically loads textures, sounds, shaders, etc. via attributes | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-VaultLoaden) |
| **PRT Particle System** | Highly customizable particle system with multiple blend modes | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System) |
| **RenderHandle Pipeline** | Client layered draw and RT post-process; shared base for PRT / Models3D / Actor | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-RenderHandle-Pipeline) |
| **TP Tile Entity System** | Powerful tile processor with network sync and persistent storage | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-TP-Entity) |
| **UI System** | Flexible UI framework with multi-layer rendering and independent logic updates | [View Docs](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI) |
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

**Advanced reading order:** RenderHandle, DataModules, Narrative, and Models3D follow「5-min quick start → Level 1/2/3 → API reference → FAQ」. For narrative persistence, read DataModules before Narrative. Read RenderHandle before Models3D for pipeline context.

You can use it to achieve various effects without having to build everything from scratch.

## How to use this mod?

Assuming you're using **VS2022** for **TML development**, you just need to set this mod as a prerequisite dependency. After appropriate project configuration, you can use the APIs provided by the mod during development.

You can download the source code, compile it, and get the mod's executable dll file, which you can reference in your project.

For the detailed process, please refer to: [Mod Prerequisite Reference](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference "Click to jump to this section")

## Example Mod

It is recommended to refer to the **[InnoVaultExample](https://github.com/hocha113/InnoVaultExample)** project, which contains practical usage examples for each system.

## Notes

Developers are free to use, edit, and modify the source code of **InnoVault**, but please do not embed the source code directly into your mod, as it violates the mod's open-source policy.

Although not recommended, you can directly embed the **InnoVault** dll file and reference it internally. In this case, you do not need to set **InnoVault** as a prerequisite, but if you choose to do so, please mention **InnoVault** in your mod's description.

---

## Navigation

| Previous | Home | Next |
|----------|------|------|
| [Models3D System](https://github.com/hocha113/InnoVault/wiki/en-Models3D-System) | Home | [Mod Prerequisite Reference](https://github.com/hocha113/InnoVault/wiki/en-Mod-Prerequisite-Reference) |
