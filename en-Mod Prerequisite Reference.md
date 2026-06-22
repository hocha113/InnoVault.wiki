> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## Expanded coverage on innovault.wiki

- [Installation and Reference](https://innovault.wiki/en/getting-started/installation/)
- [IVaultLoader Integration](https://innovault.wiki/en/getting-started/ivault-loader/)
- [Architecture Overview](https://innovault.wiki/en/core/architecture/)
- [VaultType Registry](https://innovault.wiki/en/core/vault-type/)
- [Getting Started](https://innovault.wiki/en/getting-started/)

[中文版本](https://github.com/hocha113/InnoVault/wiki/模组前置引用)

## Mod prerequisite setup

Add to your mod project's **build.txt**:

```
modReferences = InnoVault@1.9
```

**modReferences** declares dependency mods. Format: `[InternalName]@[MinVersion]`. Multiple entries use commas, e.g. `modReferences = CalamityMod@2.0.4.3, InnoVault@1.9`.

## Obtain InnoVault.dll

**Build from source:** Clone and compile; dll is usually at `InnoVault/bin/Debug/net8.0` (path varies by environment).

**Unpack tmod:** Subscribe to InnoVault on the workshop, then unpack with [TmodUnpacker](https://github.com/IVogel/tModUnpacker).

## Reference the DLL

In VS Solution Explorer, right-click **Dependencies**:

![en_1727245081421](image//en_1727245081421.png)

Click **Add Project Reference**:

![en_1727245189752](image/en_1727245189752.png)

Click **Browse**.

![en_1727245256136](image/en_1727245256136.png)

**Browse** to the InnoVault.dll directory, select the file, click **Add**:

![en_1727245359034](image/en_1727245359034.png)

## Basic Project Structure

After completing the reference, your build.txt should look similar to:

```
displayName = MyMod
author = YourName
version = 0.1
modReferences = InnoVault@1.9
```

## IVaultLoader Interface

InnoVault's `IVaultLoader` runs custom logic at mod load stages:

```csharp
public class MyLoader : IVaultLoader
{
    // Called before Mod.Load
    public void LoadData() { }
    
    // Load client resources (at the end of Mod.Load)
    public void LoadAsset() { }
    
    // Setup data (at the end of Mod.Load)
    public void SetupData() { }
    
    // Add recipes
    public void AddRecipesData() { }
    
    // Unload data (at the end of Mod.Unload)
    public void UnLoadData() { }
}
```

## Next Steps

Once configured, continue with InnoVault systems:

- [VaultLoaden Auto Resource Loading](https://github.com/hocha113/InnoVault/wiki/en-Basic-VaultLoaden)
- [PRT Particle System](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System)
- [TP Tile Entity System](https://github.com/hocha113/InnoVault/wiki/en-Basic-TP-Entity)
- [UI System](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI)
- [SaveContent Save System](https://github.com/hocha113/InnoVault/wiki/en-SaveContent-Save-System)
- [Override System](https://github.com/hocha113/InnoVault/wiki/en-Override-System)
- [SyncVar Network Sync](https://github.com/hocha113/InnoVault/wiki/en-SyncVar-Network-Sync)
- [Actor Entity System](https://github.com/hocha113/InnoVault/wiki/en-Actor-Entity-System)
- [DataModules System](https://github.com/hocha113/InnoVault/wiki/en-DataModules-System)
- [Narrative System](https://github.com/hocha113/InnoVault/wiki/en-Narrative-System)
- [Models3D System](https://github.com/hocha113/InnoVault/wiki/en-Models3D-System)

---

## Navigation

| Previous | Home | Next |
|----------|------|------|
| [Home](https://github.com/hocha113/InnoVault/wiki/en-Home) | [Home](https://github.com/hocha113/InnoVault/wiki/en-Home) | [Basic VaultLoaden](https://github.com/hocha113/InnoVault/wiki/en-Basic-VaultLoaden) |
