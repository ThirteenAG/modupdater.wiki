#### GTA3:

Here I'm going to show you how to set up a clean installation of GTA3 with some mods.

![](http://i.imgur.com/MYNA79h.png)

I'm going to use the following mods:

[Ultimate-ASI-Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/latest)

[Modloader](https://github.com/thelink2012/modloader/releases/latest)

[GTA3.WidescreenFix](https://github.com/ThirteenAG/WidescreenFixesPack/releases)

[SaveLoader](https://github.com/ThirteenAG/III.VC.SA.SaveLoader/releases/latest)

[WindowedMode](https://github.com/ThirteenAG/III.VC.SA.WindowedMode/releases/latest)

[SilentPatch](http://gtaforums.com/topic/669045-silentpatch/)

[SkyGfx](http://gtaforums.com/topic/750681-skygfx-ps2-and-xbox-graphics-for-pc/)

Modupdater can download and install files, but ini file should be configured first. Here's the ini file for the mods listed above:

    [MODS]
    d3d8.dll = https://github.com/ThirteenAG/Ultimate-ASI-Loader
    modloader.asi = https://github.com/thelink2012/modloader
    GTA3.WidescreenFix.asi = https://github.com/ThirteenAG/WidescreenFixesPack/
    III.VC.SA.SaveLoader.asi = https://github.com/ThirteenAG/III.VC.SA.SaveLoader
    III.VC.SA.WindowedMode.asi = https://github.com/ThirteenAG/III.VC.SA.WindowedMode
    SilentPatchIII.asi = https://node-js-geturl.herokuapp.com/?url=(https://www.gtagarage.com/mods/show.php?id=25368)&selector=(tr.modrow%20%3Etd:contains(SilentPatchIII)%20~%20td%20%3E%20a)
    skygfx.asi = https://node-js-geturl.herokuapp.com/?url=(http://gtaforums.com/topic/750681-skygfx-ps2-and-xbox-graphics-for-pc/)&selector=(a[href*=SkyGfx_III_VC])

Create modloader folder inside gta3's root directory, place **modupdater.asi**, **modupdater.exe** and  **modupdater.ini** inside it. Run **modupdater.exe** to start the updater. CMD window will appear indicating that the process has started, after it's done checking for files, this window should appear:

![](http://i.imgur.com/kzvtpgY.png)

Press **Download and install updates** and wait until it's done. When it's done, press **Continue** and close CMD window. Now modloader folder will have the following content:

![](http://i.imgur.com/t8rcO9h.png)

**`d3d8to9 warning: if you wish to use d3d8to9 for skygfx, ASI Loader requires global.ini file to be placed inside scripts directory. Simply move global.ini from <root>/modloader/GTA3.WidescreenFix/global.ini to <root>/scripts/global.ini. Or create one with the following content:`**

    [GlobalSets]
    UseD3D8to9=1

You're all set, now run the game and that's it.
![](http://i.imgur.com/j3yOTzh.png)