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
