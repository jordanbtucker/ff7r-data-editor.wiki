# Overview

To get started with the Final Fantasy VII Remake Data Editor to make a mod,
you'll need to understand a few topics and set up some tools. This is an
overview of the workflow. Details on how to set up these tools will be provided
further down the page.

The Data Editor works on the raw `*.uasset` and `*.uexp` game files. Those files
are contained inside the `*.pak` files in the game's installation folder. There
are two primary tools used to extract the `*.uasset` and `*.uexp` files from the
`*.pak` files, [UE Viewer](https://www.gildor.org/en/projects/umodel) (also
known as UModel) and [QuickBMS](http://aluigi.altervista.org/quickbms.htm).

With the `*.uasset` and `*.uexp` file extracted, you'll be able to use the Final
Fantasy VII Remake Data Editor to make changes to values in those files.

Finally, to test those changes in-game, you'll need to create a `*.pak` file for
your mod. The primary tool to do that is
[UnrealPak](https://github.com/allcoolthingsatoneplace/UnrealPakTool).

I highly recommend joining the [OpenFF7R](https://discord.com/invite/2DGrfZYt)
Discord server if you need additional help after reading this article. You can
find me there as jordanbtucker#5561.

# Setting Up Your Folder Structure

I recommend organizing your folders to make it easier to find the tools you
need. In this article, I'll be using the following folder structure.

- C:\\
  - Modding\\
    - FF7R\\
      - Export\\
      - Tools\\
      - Mods\\
      - Workspace\\

You can use another drive besides C:\\.

- Exports: This is where the exported game files will be kept, and they will be
  kept in the same structure as they are stored in the `*.pak` files. (e.g.
  `Export\End\Content\GameContents\DataObject\Resident\Equipment.uasset`.)
- Tools: This is where modding tools and applications will be kept. (e.g.
  `Tools\ff7r-data-editor-win32-x64\`.)
- Mods: This is where finished, packaged mods will be kept.
- Workspace: This is where work on each mod will be done. This folder should
  contain a folder for each mod you are working on. (e.g.
  `Workspace\MyFirstMod\`.)

# Extracting the Game Files

There are two primary tools to used to extract the raw `*.uasset` and `*.uexp`
files from the game's `*pak` files. For the purposes of using the Data Editor,
[UE Viewer](#ue-viewer) is recommended since it allows you to choose which files
you want to extract. If you want to extract _all_ of the game's files, then I
recommend the [QuickBMS](#quick-bms) method.

## UE Viewer

Download [UE Viewer](https://www.gildor.org/downloads) from its author's
website. Download the latest version of UE Viewer for Win32.

![Download UE Viewer](images/ue-viewer-download-v2.png)

The download is a zip file named `umodel_win32.zip`. Extract its contents to
`Tools\UEViewer`. Your `Tools` folder should have this structure.

- Tools\\
  - UEViewer\\
    - LICENSE.txt
    - readme.txt
    - SDL2.dll
    - SDL2_64.dll
    - umodel.exe
    - umodel_64.exe

Next, you'll need to download an
[updated version of UE Viewer](https://drive.google.com/file/d/1x4OfQXszI6LOeL5Iz6PKqbmhzIYVwaeN/view?usp=sharing)
patched for Final Fantasy VII Remake. This will download a zip file named
`umodel_FFVII_intergrade_v2.zip`. Extract its contents to `Tools\UEViewer\`.
Your `Tools` folder should have this structure.

- Tools\\
  - UEViewer\\
    - _(Original UE Viewer files)_
    - umodel_FFVII_intergrade_v2.exe

Now, you're ready to extract the `*.uasset` and `*.uexp` files from the game's
`*.pak` files.

Run `Tools\UEViewer\umodel_FFVII_intergrade_v2.exe`. Click the browse folder
button and select the folder where Final Fantasy VII Remake is installed. (The
default location is `C:\Program Files\Epic Games\FFVIIRemakeIntergrade\`.)
Finally, press **OK**.

![First UE Viewer Window](images/ue-viewer-first-window.png)

UE Viewer will ask for an encryption key. Copy and paste the following text into
the textbox, then press **Ok**.

```
0x23989837645C9D28BA58072B2076E895B853A7C9E1C5591B814C4FD2A2D7B782
```

![UE Viewer Encryption Window](images/ue-viewer-encryption-window.png)

After UE Viewer locates and checks the game's `*.pak` files, another window will
open. On this window, you can choose which files you want to extract. For this
tutorial, use the folder tree on the left to select
`End\Content\GameContents\DataObject\Resident\`. Find `Equipment.uasset` in the
list on the right, right-click it, and select **Save packages**.

![UE Viewer Packages Window](images/ue-viewer-packages-window.png)

On the next window, use the browse folder button to select your `Export` folder.
Ensure that **Keep directory structure** is checked, then press **OK**.

![UE Viewer Save Packages Window](images/ue-viewer-save-packages-window.png)

This will save the `*.uasset` and `*.uexp` files for the selected packages. Your
`Export` folder should have the following strcuture.

- Export\\
  - End\\
    - Content\\
      - GameContents\\
        - DataObject\\
          - Resident\\
            - Equipment.uasset
            - Equipment.uexp
