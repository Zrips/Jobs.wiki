### **Material errors in the console when loading the plugin and can't fix it?**
```
Job woodcutter has an invalid break type property: (wheat)! Material must be a block! Use /jobs blockinfo on a target block
```
If you get this console warning, from this you can know that the material you specified (or default) does not exist in your current version, so it needs to be corrected or deleted.

**Don't know how to fix it?**<br>
We can recommend that you learn how to handle console errors without consulting a developer before building a minecraft server.

### What should I do when repeat the names of materials/entities and other elements in the GUI or chat?
**This has already been fixed in the latest versions.**

Related Issues: [#459](https://github.com/Zrips/Jobs/issues/459), [#348](https://github.com/Zrips/Jobs/issues/348), [#296](https://github.com/Zrips/Jobs/issues/296), [#282](https://github.com/Zrips/Jobs/issues/282), [#288](https://github.com/Zrips/Jobs/issues/288)

**What to do?**
1. First, make sure that you using the latest or DEV version of JobsReborn.
2. Make sure you use the **full name of the materials**, **not** the ID.
3. The following is not feasible, that when Minecraft release new materials/entities etc. in a new version, unfortunately it does not have an official **Internal ID** released. This is because we use a custom enum system to support fallback versions and we need official Internal ID to work that item.
4. Try to remove the Translatable_Words file (with your language) and let it re-generate a new one. ([#367-comment](https://github.com/Zrips/Jobs/issues/367#issuecomment-495986511))