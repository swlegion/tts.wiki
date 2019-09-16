_This page is currently a draft, and is not guaranteed to be correct or up to date._

# Getting Started

To _contribute_ changes to the mod (i.e. not just [local edits][0]), you must install additional tools to be able to _checkout_ a _copy_ (called a "fork") of this project, make edits, and then send them for review to be merged back into the project, and later released to the general public.

If this is your first time ever using tools like "Git" or "GitHub", you may be interested in this [GitHub help article][1].

[0]: https://github.com/swlegion/tts/wiki/Editing-the-Mod
[1]: https://help.github.com/en/articles/set-up-git

## Requirements

* Install [Git][2]. Optionally, the [Github Desktop Client][3] can be useful.
* Install [Node and NPM][4].

[2]: https://git-scm.com/
[3]: https://desktop.github.com/
[4]: https://nodejs.org/en/download/

## Syncing to the Mod

We intend to have a more automated process in the future, but for now we provide helper commands:

```
# Overwrites src/lua with the scripts from the currently executing mod/save file.
$ npm run read

# Overwrites the currently executing mod/save file with the files in src/lua.
$ npm run write
```
