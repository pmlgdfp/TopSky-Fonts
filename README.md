# TopSky Fonts

The numbers of the areas grow with the zoom.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest) · [Manual in PDF](manual/TopSky-Fonts-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/TopSky-Fonts/total?label=downloads)

![TopSky Fonts](images/topsky-fonts.png)

## Install and use, in short

1. Download [`TopSky-Fonts-Quick.exe`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. Change the zoom of the radar: the numbers of the areas follow it.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**TopSky Fonts** uses a thin font for the numbers of the TopSky areas and changes their size with the zoom: small from far, large from near.

### What it is for

- Read the levels of the areas without covering the map.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`TopSky-Fonts-Quick.exe`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`TopSky-Fonts-Setup.exe`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts-Setup.exe) | Normal. Installer where you choose the folder. |
| [`TopSky-Fonts.zip`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`TopSky-Fonts.dll`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/TopSky-Fonts.dll) | Only the plug-in. |
| [`Radar-Areas.ttf`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/Radar-Areas.ttf) | The font of the numbers of the areas. |
| [`Radar-Sans.ttf`](https://github.com/pmlgdfp/TopSky-Fonts/releases/latest/download/Radar-Sans.ttf) | The font of the numbers of the map. |

### The quick way

1. Close EuroScope.
2. Double-click **TopSky-Fonts-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **TopSky Fonts** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **TopSky-Fonts-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **TopSky-Fonts-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **TopSky-Fonts.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.
3. Copy **Radar-Areas.ttf** to the same folder too.
4. Copy **Radar-Sans.ttf** to the same folder too.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **TopSky-Fonts.dll**.
3. Click **TopSky Fonts** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **TopSky-Fonts-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **TopSky-Fonts-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **TopSky Fonts**, press **Unload** and delete the file. EuroScope goes back to what it was.

## On the radar

### The same area, from far and from near

![The same area, from far and from near](images/topsky-fonts-numbered.png)

| No. | What it is |
|---|---|
| **1** | From far, 10 points. |
| **2** | From near, up to 34 points. |

## Step by step

### Using it

1. Open EuroScope. The first time the plug-in says **ready**: close and open it again.
2. Change the zoom of the radar: the numbers follow it.

## If something goes wrong

| Problem | What to do |
|---|---|
| The numbers do not change size. | The files **Radar-Areas.ttf** and **Radar-Sans.ttf** have to be in the same folder as the plug-in. Close and open EuroScope twice. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/TopSky-Fonts/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh TopSky-Fonts
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
