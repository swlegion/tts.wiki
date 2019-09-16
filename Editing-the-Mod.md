_This page is currently a draft, and is not guaranteed to be correct or up to date._

# Getting Started

## Requirements

* Download the free [Atom Editor][2] (recommended by the [official Table Top Simulator website][1]).
* Install the [official Table Top Simulator plugin][3] for Atom.

[1]: https://api.tabletopsimulator.com/
[2]: https://atom.io/
[3]: https://github.com/Berserk-Games/atom-tabletopsimulator-lua/wiki/Installation

## Hello, World

You can make freely make any edits you'd like directly into your (local) copy of the mod. This will _not_ affect any other users, but you _will_ need to revert the changes to play normally (or uninstall and re-install the mod) for now. As an example, let's make a small edit, and make `Luke Skywalker` a _speed 3_ hero, instead of _speed 2_.

First, open `Global.-1.ttslua`. This has global script information, including stats and models for every unit and card in the game, currently. Using the "find function" (i.e. CTRL-F, or similar), find the following line:

```
unitInfo.lukeSkywalker = {}
```

A few lines lower, you will see:

```
unitInfo.lukeSkywalker.selectedSpeed = 2
```

Change that `2` to a `3`, and then save (i.e. CTRL-S, or similar). Back in the mod, you should see that reflected!

![An example of the change](https://user-images.githubusercontent.com/168174/64983232-e87fb400-d874-11e9-8db2-4c7b596efa41.png)