####GTA3:

Here I'm going to show you how to set up a clean installation of GTA3 with some mods.

![](http://i.imgur.com/MYNA79h.png)

Download [widescreen fix](http://thirteenag.github.io/wfp#gta3), it contains asi loader.
Download [modloader](https://github.com/thelink2012/modloader/releases/latest).
Install it as usual. Then I usually move all modloader files(modloader.asi, Readme.txt, Leia-me.txt) from root to modloader folder. Also widescreen fix can be moved inside modloader folder as well.
Download more mods and install it to modloader folder. In this case, I'm going to use the following:

[SaveLoader](https://github.com/ThirteenAG/III.VC.SA.SaveLoader/releases/latest)

[WindowedMode](https://github.com/ThirteenAG/III.VC.SA.WindowedMode/releases/latest)

[SilentPatch](http://gtaforums.com/topic/669045-silentpatch/)

[SkyGfx](http://gtaforums.com/topic/750681-skygfx-ps2-and-xbox-graphics-for-pc/)

When everything is installed, file structure inside modloader folder should be something like this:

    |   Leia-me.txt
    |   modloader.asi
    |   modloader.ini
    |   modloader.log
    |   Readme.txt
    |   
    +---GTA3.WidescreenFix
    |       GTA3.WidescreenFix.asi
    |       GTA3.WidescreenFix.ini
    |       
    +---III.VC.SA.SaveLoader
    |       III.VC.SA.SaveLoader.asi
    |       III.VC.SA.SaveLoader.ini
    |       
    +---III.VC.SA.WindowedMode
    |       III.VC.SA.CoordsManager.exe
    |       III.VC.SA.WindowedMode.asi
    |       
    +---SilentPatchIII
    |       SilentPatchIII.asi
    |       
    \---skygfx_III_VC
        |   d3d8.dll
        |   README.txt
        |   rwd3d9.dll
        |   skygfx.asi
        |   
        +---III
        |   |   skygfx.ini
        |   |   
        |   \---neo
        |           carTweakingTable.dat
        |           neo.txd
        |           rimTweakingTable.dat
        |           worldTweakingTable.dat
        |           
        \---VC
            |   skygfx.ini
            |   
            \---neo
                    carTweakingTable.dat
                    neo.txd
                    rimTweakingTable.dat
                    worldTweakingTable.dat

Root folder is clean and serene.
![](http://i.imgur.com/qEQAFzM.png)

-------------------------------
Now it is time to [download the updater](https://github.com/ThirteenAG/modupdater/releases).
Extract **modupdater.asi**, **modupdater.ini** and/or **modupdater.exe** inside **scripts** folder. To be able to update all .asi files inside modloader folder, open **modupdater.ini** and set `NameRegExp = ".*"` .  `Extension = "asi"` is already set by default. Also set **ScanFromRootFolder = 1**, because scripts folder doesn't have any mods.
[Ultimate ASI Loader v2.6](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/latest) can load **modupdater.asi** from modloader folder as well. I you have UAL v2.6 or later, you can put modupdater.asi/modupdater.ini to modloader folder instead of scripts. In that case you don't have to use **ScanFromRootFolder** option.

Modloader has 5 mods and it is also possible to update modloader itself. So I need to set up 6 different sources for mods in **modupdater.ini** (Url, Url1, Url2, Url3, Url4, Url5 parameters under API section).

 1. For widescreen fix I don't have to do anything, it's already preconfigured, Url contains the following string: `"https://api.github.com/repos/ThirteenAG/WidescreenFixesPack/releases"`
 2. For ModLoader: 
`"https://api.github.com/repos/thelink2012/modloader/releases"`
 3. For SaveLoader:
`"https://api.github.com/repos/ThirteenAG/III.VC.SA.SaveLoader/releases"`
 4. For WindowedMode:
`"https://api.github.com/repos/ThirteenAG/III.VC.SA.WindowedMode/releases"`
 5. For SilentPatch:
`"https://node-js-geturl.herokuapp.com/?url=(https://www.gtagarage.com/mods/show.php?id=25368)&selector=(tr.modrow%20%3Etd:contains(SilentPatchIII)%20~%20td%20%3E%20a)"`
 6. For SkyGfx:
`"https://node-js-geturl.herokuapp.com/?url=(http://gtaforums.com/topic/750681-skygfx-ps2-and-xbox-graphics-for-pc/)&selector=(a[href*=SkyGfx_III_VC])"`

At this point, SilentPatch and SkyGfx don't use github releases, so in order to acquire a direct link of the mod, I made a [small service for that](https://github.com/ThirteenAG/node-js-geturl#usage).

Final ini:

    [FILE]
    NameRegExp = ".*"
    Extension = "asi"
    WebUrl = "https://thirteenag.github.io/wfp"
    
    [API]
    Url = "https://api.github.com/repos/ThirteenAG/WidescreenFixesPack/releases"
    Url1 = "https://api.github.com/repos/thelink2012/modloader/releases"
    Url2 = "https://api.github.com/repos/ThirteenAG/III.VC.SA.SaveLoader/releases"
    Url3 = "https://api.github.com/repos/ThirteenAG/III.VC.SA.WindowedMode/releases"
    Url4 = "https://node-js-geturl.herokuapp.com/?url=(https://www.gtagarage.com/mods/show.php?id=25368)&selector=(tr.modrow%20%3Etd:contains(SilentPatchIII)%20~%20td%20%3E%20a)"
    Url5 = "https://node-js-geturl.herokuapp.com/?url=(http://gtaforums.com/topic/750681-skygfx-ps2-and-xbox-graphics-for-pc/)&selector=(a[href*=SkyGfx_III_VC])"
    
    [MISC]
    ScanFromRootFolder = 0
    UpdateUAL = 1
    SkipUpdateCompleteDialog = 0
    OutputLogToFile = 0
    
    [DEBUG]
    AlwaysUpdate = 0

And you're all set. In case you want to test the results, set **`AlwaysUpdate`** to **1** and launch the game. This dialog should appear:

![](http://i.imgur.com/K28VGPd.png)