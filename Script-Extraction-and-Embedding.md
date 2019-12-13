We use [NodeJS][NodeJS] to write and maintain helper scripts for [working with the mod][Wiki].

[NodeJS]: https://nodejs.org/en/
[Wiki]: https://github.com/swlegion/tts/wiki/Contributing#scripting

The scripts are located and may be edited in https://github.com/swlegion/tts/tree/master/script.

There are currently two supported commands:

## Embed

If you edit any files in `mod/src/**`, for example, `mod/src/~global.lua`, you will need to run a command in order to _embed_ any edited `.lua` files back into the mod. To do so, run the following command in the `tts` project root directory:

```bash
$ npm run embed
```

This will automatically edit `mod/StarWarsLegion.json`. To see the changes, you will need to re-load the mod.

## Extract

If you edit files _outside_ of `mod/src/**` (e.g. using Atom or otherwise), you will need to run a command in order to _extract_ any edited `.lua` files to the source directory (e.g. for code review). To do so, run the following command in the `tts` project root directory:

```bash
$ npm run extract
```