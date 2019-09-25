_This page is currently a draft, and is not guaranteed to be correct or up to date._

# Getting Started

To _contribute_ changes to the mod (i.e. not just [local edits][0]), you must install additional tools to be able to _checkout_ a _copy_ (called a "fork") of this project, make edits, and then send them for review to be merged back into the project, and later released to the general public.

If this is your first time ever using tools like "Git" or "GitHub", you may be interested in this [GitHub help article][1].

[0]: https://github.com/swlegion/tts/wiki/Editing-the-Mod
[1]: https://help.github.com/en/articles/set-up-git

## Requirements

* Install [Git][2]. Optionally, the [Github Desktop Client][3] can be useful.
* Create a [GithHub Account][4].
* `Fork` this repository, and then `Clone` to your computer.

[2]: https://git-scm.com/
[3]: https://desktop.github.com/
[4]: https://github.com/join

## Source Control

_Currently this repository is **not** the source of truth, and is merely a mirror of a (potentially outdated) copy of the mod. In the future, this will become the source of truth, and every change to the mod will be reflected (and uploaded) here before Steam. Additionally, some Lua scripts are only reflected in the mod JSON file, and not as a `.ttslua` file._

When developing, it is recommended to make a symbolic link between your `Tabletop Simulator > Saves` folder, and the current GitHub repository. For example, on Windows, something like this:

```
mklink /J \
  "C:\Users\$USER\Documents\My Games\Tabletop Simulator\Saves\StarWarsLegionDev" \
  "C:\Users\$USER\Documents\GitHub\swlegion-tts-mod"
```

Then you will be able to load (and edit) the mod directly from within Tabletop Simulator:

![A new folder exists!](https://user-images.githubusercontent.com/168174/65109517-240da180-d98d-11e9-9a06-56f577d1a4ad.png)

Navigate to the `mod` sub-folder, and you should see this:

![Opening the mod from Git](https://user-images.githubusercontent.com/168174/65109514-23750b00-d98d-11e9-8c42-851be3c58707.png)

# Resources

* [Beginners Guide to TTS Scripting][BEGINNERS]
* [Intermediate Guide to TTS Scripting][INTERMEDIATE]
* [TTSCarcassonne][]: A mod that has good practices in terms of being hosted on GitHub.
* [Programming in Lua First Edition][LUA-1ST]
* [Learn Lua in 15 Minutes][LUA-IN-15]
* [Moonsharp][]: The interpreter that executes the Lua code within TTS.
* [TTS Lua Code Snippets][TTS-CODE-SNIPPETS]: Code snippets that demonstrate various functions/calls for TTS.
* [TTS Scripting Forums][TTS-FORUMS]: Scripting Forum for TTS.
* [Inluded Standard Libraries][STD-LIBS]: A list of which standard Lua libraries are supported within TTS.
* [Introduction to TTS Terminology][INTRO-TTS]: All events/classes/functions specific to TTS' Lua scripting.
* [TTS Lua Extractor][LUA-EXTRACTOR]

[BEGINNERS]: https://steamcommunity.com/sharedfiles/filedetails/?id=714904631
[INTERMEDIATE]: https://steamcommunity.com/sharedfiles/filedetails/?id=879449506
[TTSCarcassonne]: https://github.com/DinnerBuffet/TTSCarcassonne
[LUA-1ST]: https://www.lua.org/pil/contents.html
[LUA-IN-15]: http://tylerneylon.com/a/learn-lua/
[Moonsharp]: http://www.moonsharp.org/
[TTS-CODE-SNIPPETS]: https://steamcommunity.com/sharedfiles/filedetails/?id=724540431
[TTS-FORUMS]: http://www.berserk-games.com/forums/forumdisplay.php?28-Scripting
[STD-LIBS]: https://api.tabletopsimulator.com/
[INTRO-TTS]: https://api.tabletopsimulator.com/intro/
[LUA-EXTRACTOR]: https://github.com/KarateSnoopy/TTSLuaExtractor