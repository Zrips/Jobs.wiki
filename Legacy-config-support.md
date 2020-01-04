### **Material errors in the console when loading the plugin and can't fix it?**

Don't worry, you will find the files that you are using and download or just copy them.

We've created this because we get a lot of feedback that is easy to fix, only the user needs to rewrite/delete the materials/entites..., but they don't even know it.

<hr>

**Here are the files:**

**For 1.13+:**
- No need to download because all items/entities are work.

**For 1.12 and under:** [jobConfig (1.12 and under)](https://www.dropbox.com/sh/71w1nyc49gkjzxt/AADtinEWQuvdFsUMEUfAMB0Ra?dl=0)
- For legacy items find: https://github.com/Zrips/Jobs/wiki/Legacy-items

**For 1.8:** [jobConfig (1.8)](https://www.dropbox.com/s/iknqcm3ajmgnt8i/jobConfig.yml?dl=0)
- For legacy items find: https://github.com/Zrips/Jobs/wiki/Legacy-items

### What should I do when repeat the names of materials/entities and other elements in the GUI or chat?

**This has already been fixed in the latest versions.**

Related Issues: [#459](https://github.com/Zrips/Jobs/issues/459), [#348](https://github.com/Zrips/Jobs/issues/348), [#296](https://github.com/Zrips/Jobs/issues/296), [#282](https://github.com/Zrips/Jobs/issues/282), [#288](https://github.com/Zrips/Jobs/issues/288)

**What to do?**

1. First, make sure that you using the latest or DEV version of JobsReborn.
2. Make sure you use the **full name of the materials**, **not** the ID.
3. The following is not feasible, that when Minecraft release new materials/entities etc. in a new version, unfortunately it does not have an official **Internal ID** released. This is because we use a custom enum system to support fallback versions and we need official Internal ID to work that item.
4. Try to remove the Translatable_Words file (with your language) and let it re-generate. ([#367-comment](https://github.com/Zrips/Jobs/issues/367#issuecomment-495986511))

_More later_