**Overrides** are files that should be copied into the Minecraft instance folder (`.minecraft`).

A Parcel modpack definition can have an `overrides` folder next to the [`pack.toml`](https://github.com/trashbyte/parcel/wiki/Pack.toml-format) file. Parcel can then copy these files to the instance folder for the user as part of the modpack installation / update procedure.

The structure inside the `overrides` folder should mirror the structure of the `.minecraft` folder (containing folders for `config`, `defaultconfigs`, `resourcepacks`, etc). Any subset of the folders can be included; whichever files exist will be copied.

## Specifying external overrides

Not implemented yet! Coming soon.

Once implemented, you'll be able to specify a URL (or other sources?) for the contents of `overrides`. This lets you distribute the modpack definition as a lone `pack.toml` file without any other supporting files.