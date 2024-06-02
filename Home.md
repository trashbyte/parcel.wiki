Welcome to the Parcel wiki!

## Parcel usage (for users)

By default, Parcel loads without a pack opened. In this state, there's just one button - it lets you choose a `pack.toml` file to load.

Parcel also needs to know where your local Minecraft instance folder is (the `.minecraft` folder). The path to this folder is stored in a `local.txt` file so you don't need to specify it every time you open Parcel. If the `local.txt` file doesn't exist yet, you will be prompted to select an instance folder. You should only need to do this once.

Once a pack is loaded (and a local instance folder provided), the main mod list interface will appear.

<p align="center"><img src="https://github.com/trashbyte/parcel/blob/main/doc/ss1.png" alt="screenshot of the main interface" width="60%"/></p>

At the top of the window you'll find the app toolbar:

<p align="center"><img src="https://github.com/trashbyte/parcel/blob/main/doc/toolbar.png" alt="Parcel toolbar" /></p>

* **A**: This button opens the side menu
* **B**: The name of the open modpack
* **C**: The client/server mode switch. Use this to select whether you're installing mods for a client or for a server.
* **D**: Press this button to copy all `overrides` files for the pack into your local Minecraft instance.
* **E**: Press this button to download all pending mods that need downloading (you'll be able to pick from the optional mods).

The side menu contains a few options:

<p align="center"><img src="https://github.com/trashbyte/parcel/blob/main/doc/side-menu.png" alt="Parcel side menu" /></p>

At the top you'll find a summary of the current modpack and the game version and loader it supports. Below that are a few buttons:

* **Open Pack**: Use this to open a different modpack.
* **Close Pack**: Use this to close the current modpack and return to the start screen.
* **Set Local Instance Path**: This button allows you to change the currently selected local Minecraft instance associated with this modpack. This selection will be saved to `local.txt`.
* **Clean Leftover Mods**: This button searches through the `mods` folder for any extraneous files left behind from previous updates and prompts you to delete them. Having leftover mods in the `mods` folder can cause problems when running the game, and this is a fast and easy way to remove them. You'll be prompted with a dialog where you can choose which files to delete, so that any files you've placed intentionally can be retained.

Pressing the **Download All** button at the top will prompt you to choose which optional mods you wish to install:

<p align="center"><img src="https://github.com/trashbyte/parcel/blob/main/doc/optional-list.png" alt="Parcel optional mods prompt" /></p>

Files already present will be selected by default, but deselecting optional items does not delete them. Use the **Remove** button (described below) to remove optional mods.

Each mod in the pack (for the currently selected side - client or server) will appear as a row in the list in the center of the window:

<p align="center"><img src="https://github.com/trashbyte/parcel/blob/main/doc/mod-entry.png" alt="Parcel mod list entry" /></p>

* **A**: An icon indicating the mod's source.
* **B**: The thumbnail for the mod.
* **C**: The name of the mod.
* **D**: The note attached to this mod, if any.
* **E**: The status of the mod (details below).
* **F**: Indicates whether the mod is optional or required.
* **G**: Download / delete button (details below).

## Parcel usage (for modpack authors)

TODO