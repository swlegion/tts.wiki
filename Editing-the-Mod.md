_This page is currently a draft, and is not guaranteed to be correct or up to date._

# Getting Started

## Requirements

* Download the free [Atom Editor][2] (recommended by the [official Table Top Simulator website][1]).
* Install the [official Table Top Simulator plugin][3] for Atom.

[1]: https://api.tabletopsimulator.com/
[2]: https://atom.io/
[3]: https://github.com/Berserk-Games/atom-tabletopsimulator-lua/wiki/Installation

## Hello, World

You can make freely make any edits you'd like directly into your (local) copy of a saved game using the mod. This will _not_ affect any other users, and will not overwrite the public version of the mod - only your current local saved game. As an example, let's make a small edit, and make `Luke Skywalker` a _speed 3_ hero, instead of _speed 2_.

First, start Table Top Simulator - Star Wars Legion, and immediately save (using "Save & Load"), and then **load that saved game**.

Next, open Atom, and edit the file `Global.-1.ttslua`. This has global script information, including stats and models for every unit and card in the game, currently. Using the "find function" (i.e. CTRL-F, or similar), find the following line:

```
unitInfo.lukeSkywalker = {}
```

A few lines lower, you will see:

```
unitInfo.lukeSkywalker.selectedSpeed = 2
```

Change that `2` to a `3`, and then save (i.e. CTRL-S, or similar). Then save your changes to the mod:

![Save and Play](https://user-images.githubusercontent.com/168174/64985956-e28cd180-d87a-11e9-81a1-506251d43f40.png)

Back in the mod, you should see that reflected!

![An example of the change](https://user-images.githubusercontent.com/168174/64986359-ad34b380-d87b-11e9-847e-aabf85c46068.png)

# References

## Installed Mod on Disk

Depending on your OS, the cached/installed version of the mod is either in

* Linux/OSX: `/home/$USER/My Games/Tabletop Simulator/Mods/`
* Windows: `C:\Users\$USER\Documents\My Games\Tabletop Simulator\Mods\`

On [Steam, the Legion TTS Mod][0] is ID#`1159576143`, so the files we are interested in are here:

```
Mods
└── Workshop
    ├── 1159576143.json
```

[0]: https://steamcommunity.com/sharedfiles/filedetails/?id=1159576143

## "Live" Mod (Editing with the Atom Editor)

Depending on your OS, the temporary copy of the mod is in a local temporary folder.

* Linus/OSX: TBD
* Windows: `C:\Users\$USER\AppData\Local\Temp\TabletopSimulator\Tabletop Simulator Lua\`

The various `*.ttslua` files are the different scripts that are part of the mod. At the time of this writing, it is not supported to _rename_ any of these files, even if they are completely mysteriously named (e.g. `.99f1c8.ttslua`), so we will be relying on comments and documentation for now.