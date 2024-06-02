This page documents the pack.toml format. It uses the [TOML](https://toml.io/) format which is simple and easy to use. The pack.toml format is designed to easily be edited by hand. A pack.toml file should contain a `[pack]` section containing pack metadata, and one `[[mod]]` section for each mod in the pack. Details below.

## Pack metadata

```toml
[pack]
version = 1
name = "Example modpack"
authors = [ "byte", "also byte" ]
packVersion = "0.1"
mcVersion = "1.18.2"
loader = "forge"
loaderVersion = "40.2.0"
```

| Field | Description |
|-------|-------------|
| `version` | The version of the pack.toml format. Right now `1` is the only version. |
| `name` | The name of the modpack. |
| `authors` | A list of modpack authors. |
| `packVersion` | A version specifier for the modpack, in `major.minor` format. Generally, the minor version should increase for small, non-breaking changes, and the major version should increase (resetting the minor version to zero) when big changes are made, especially those that might make saves incompatible or anything like that. |
| `mcVersion` | The Minecraft version this modpack is for. |
| `loader` | The type of modloader used (currently not used for anything). |
| `loaderVersion` | The version of the modloader (currently not used for anything). |

All fields are required. There should only be one `[pack]` section in a pack.toml file.

## Mods

```toml
[[mod]]
name = "Customizable Player Models"
filename = "Customizable Player Models.jar"
server = "unsupported"
client = "optional"
source = { type = "modrinth", project = "h1E7sQNL", version = "VvDjNlZJ" }
note = "client-side only, totally optional"
```

| Field | Required? | Description |
|-------|-----------|-------------|
| `name` | Yes | A user-friendly name for the mod (cosmetic only). |
| `filename` | No | A name for the downloaded mod file. This doesn't affect mod functionality, but it does make the `mods` folder slightly less ugly to look at. Filename should not contain any of the following characters: `/\:*"?<>\|`. If no filename is specified, it defaults to the mod name (with invalid characters removed). |
| `server` | Yes | The server-side mod usage (see details below). |
| `client` | Yes | The client-side mod usage (see details below). |
| `source` | Yes | The source to download the mod from (see details below). |
| `note` | No | A note attached to the mod entry. Useful for keeping track of what mods a certain library is included for, for example. |

There should be one `[[mod]]` section for each mod in the pack.

## Mod usage

These are the valid options for the `server` and `client` fields:

* `required` - mod is required on this side.
* `optional` - mod can be enabled or disabled on this side without issues.
* `unsupported` - mod does not run on this side.
* `excluded` - mod *can* run on this side, but it was intentionally excluded from the pack. This is functionally the same as `unsupported`, but makes it clearer that the mod is excluded by design.

## Mod sources

Each mod source has a different format for the `source` field.

### Modrinth

```toml
source = { type = "modrinth", project = "h1E7sQNL", version = "VvDjNlZJ" }
```

| Sub-field | Description |
|-------|-------------|
| `type` | the value "modrinth" designates a mod sourced from Modrinth. |
| `project` | the Modrinth project ID for the mod. |
| `version` | the Modrinth version ID for the specific version of the mod used in the pack. |

### CurseForge

```toml
source = { type = "curseforge", project = "240630", file = "3831559" }
```

| Sub-field | Description |
|-------|-------------|
| `type` | the value "curseforge" designates a mod sourced from CurseForge. |
| `project` | the CurseForge project ID for the mod. |
| `file` | the CurseForge file ID for the specific version of the mod used in the pack. |

### Git repository

Not implemented yet! Coming soon.

### Plain URL

Not implemented yet! Coming soon.