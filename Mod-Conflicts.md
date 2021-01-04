First of all, use [RimPy Mod Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1847679158) to sort and manage mods.  
It is suggested you load DocWorld low in your mod list if you don't know how to sort.  
However for specific conflicts created due to patching mods, or adding/changing content, see the notes below.  
***
***
### Known Issues
*******

- Vanilla RimWorld does not properly account for dropdowns. This may lead to some architect gizmos improperly displayed on a game load, as the dropdown has not yet been selected. Select the dropdown and things will be normalized.

- Any mod that makes items stuffable(meaning they can be made from multiple material types) that are either:
> - In a dropdown menu
> - Already stuffed by DocWorld  

- Harmless error logged on game start if [Rimefeller](https://github.com/Dubwise56/Rimefeller) is loaded. This is due to DocWorld removing an architect category and Rimefeller postfixing items back into the removed category. Likely related, two floor types "LinoFlagstoneBase" and "LinoTileStoneBase" will be bugged and inconsistently visible in the architect menu.

- If using [Storage Solutions](https://steamcommunity.com/sharedfiles/filedetails/?id=895944018) and [LWM's Deep Storage](https://steamcommunity.com/sharedfiles/filedetails/?id=1617282896) you will have duplicate Storage categories. This has nothing to do with DocWorld, but I do not remove the extra category b/c it's required for SS to function.

- Not a DocWorld issue, but to get full compatibility with [Simple Chains: Leather](https://github.com/Dubwise56/Rimefeller) you should also use the mod [Universal Fermenter](https://steamcommunity.com/workshop/filedetails/?id=2073225100).
*******
### Dependent On
******* 
[D9 Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2037445541)
*******
### Incompatible With
******* 
[Functional Vanilla Expanded Props](https://steamcommunity.com/sharedfiles/filedetails/?id=2103216991) -- Features are in DocWorld  
[Simple Chains: Leather UF Patch](https://steamcommunity.com/sharedfiles/filedetails/?id=2109934656) -- Features are in DocWorld  
[VFE Farming - Dubs Bad Hygiene](https://steamcommunity.com/sharedfiles/filedetails/?id=2171392490) -- Features are in DocWorld  
[[D] Simple Chains: Leather UF Patch](https://steamcommunity.com/sharedfiles/filedetails/?id=2109934656) -- Features are in DocWorld
*******
### Load Order Rules
*******
- Requires loading below [HH.MaterialsForToolCabinet](https://steamcommunity.com/sharedfiles/filedetails/?id=2222818785)
- Requires loading below [JPT.OpenTheWindows](https://steamcommunity.com/sharedfiles/filedetails/?id=1971860929)
- Requires loading below [Mlie.Fermenter](https://github.com/PeladorRW/Fermenter)
- Requires loading below [Mlie.Insulation](https://steamcommunity.com/sharedfiles/filedetails/?id=1832114425) AND [Mlie.RimPlas](https://steamcommunity.com/sharedfiles/filedetails/?id=1595134449) if BOTH mods are used.
- Requires loading below [NanoCE.GlassLights](https://steamcommunity.com/sharedfiles/filedetails/?id=826153738)
- Requires loading below [Nif.ArchitectExpanded.FencesTabPatch](https://steamcommunity.com/sharedfiles/filedetails/?id=2050863037)
- Requires loading below [Oreno.VFEFarming.VGPGardenTools](https://steamcommunity.com/sharedfiles/filedetails/?id=2173218958)
- Requires loading below [OskarPotocki.VanillaFactionsExpanded.MedievalModule](https://steamcommunity.com/sharedfiles/filedetails/?id=2023513450)
- Requires loading below [Owlchemist.GloomyVanilla](https://steamcommunity.com/sharedfiles/filedetails/?id=1697864590)
- Requires loading below [Owlchemist.SimpleChains.Leather](https://steamcommunity.com/workshop/filedetails/?id=1713884017)
- Requires loading below [Owlchemist.SimpleChains.Lumber](https://steamcommunity.com/sharedfiles/filedetails/?id=1708709952)
- Requires loading below [Rikiki.FishIndustry](https://github.com/Rikiki123456789/Rimworld/tree/master/FishIndustry/FishIndustry/FishIndustry)
- Requires loading below [Terragg.ExtendedStorage.Extended](https://github.com/Terragg/Extended-Storage-Extended)
- Requires loading below [VanillaExpanded.VBrewE](https://steamcommunity.com/sharedfiles/filedetails/?id=2186560858)
- Requires loading below [VanillaExpanded.VFEFarming](https://steamcommunity.com/sharedfiles/filedetails/?id=1957158779)
- Requires loading below [cucumpear.animalbeds](https://steamcommunity.com/sharedfiles/filedetails/?id=1111387020)
- Requires loading below [dninemfive.d9framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2037445541)
- Requires loading below [jamaicancastle.RF.fertilefields](https://ludeon.com/forums/index.php?topic=46165.msg439107#msg439107)
- Requires loading below [sarg.alphabiomes](https://steamcommunity.com/sharedfiles/filedetails/?id=1841354677)
- Requires loading below [spdskatr.projectrimfactory](https://steamcommunity.com/sharedfiles/filedetails/?id=2033979700)
- Requires loading below [syrchalis.metallicbatteries](https://steamcommunity.com/sharedfiles/filedetails/?id=1489425285)
- Requires loading below [trasheddt.industrialisation](https://steamcommunity.com/sharedfiles/filedetails/?id=1463579055)
- Requires loading below [wofl.MoreFurnitureUpdated](https://steamcommunity.com/sharedfiles/filedetails/?id=2018490850)
- Requires loading below [zymex.GloomyVanillaOverhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=1883678698)