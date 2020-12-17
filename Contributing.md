Contributing to the Table Top Simulator Mod is easy, but requires some pre-installed tools, and some basic knowledge of [Table Top Simulator][TTS], of [Git][GIT] and [GitHub][GIT-HUB], and sometimes [Lua][LUA], the scripting language used by Table Top Simulator. This article goes through contributing a simple change to the Mod. You may also be interested in the [resources](#resources) section to learn more about tools used.

[TTS]: https://kb.tabletopsimulator.com/
[GIT]: https://git-scm.com/
[GIT-HUB]: https://github.com/
[LUA]: https://www.lua.org/

# Getting Started

* Install [Git][GIT]. Git is used for [source control][SOURCE-CONTROL] or version control for the mod.
  * Alternatively, you could install the [GitHub Desktop App][GIT-HUB-APP]
* Install a text editor. We recommend [Visual Studio Code][VS-CODE] or [Atom][ATOM], but you can use anything.
* Install [Node][NODE]. Node is a JavaScript Virtual Machine we use to run various development tools and scripts.
* Login or create a [GitHub][GIT-HUB] account. GitHub is where we host the source code for the mod.

[SOURCE-CONTROL]: https://en.wikipedia.org/wiki/Version_control
[GIT-HUB-APP]: https://desktop.github.com/
[NODE]: https://nodejs.org/en/
[VS-CODE]: https://code.visualstudio.com/
[ATOM]: https://atom.io/

Once you have all the necessary tools installed and accounts created, navigate to https://github.com/swlegion/tts. You will need to [fork][FORK] a copy of the repository into your personal account. You will be [making edits](#making-edits) to your local copy of the mod (and it can't effect anyone else), so don't worry about making any mistakes.

Then you will [clone][CLONE] a copy to your local PC. You will then be editing these files on your PC, and when you're ready, [proposing a change](#proposing-a-change) to the mainline repository (i.e. https://github.com/swlegion/tts).

[FORK]: https://help.github.com/en/github/getting-started-with-github/fork-a-repo
[CLONE]: https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository

After cloning the repository, run the following command to install all the required Node packages on your system:

```bash
$ npm install
```

# Making Edits

The mod is stored in a fairly complicated [JSON Format](https://github.com/swlegion/tts/wiki/Save-File-Format), that is non-intuitive to edit directly (it is possible, but highly recommended against). Depending on whether you are editing _scripting_, _assets_, or _both_, you will edit a few different ways. Ultimately the change will be folded back into the JSON file.

## Scripting

In the `mod/src` folder, there are copies of most (but not all) Lua scripts.

For example, to give Han Solo `Speed: 3`:

1. Open `mod/src/~global.lua`
2. Find the line that states `unitInfo.hanSolo.selectedSpeed = 2`
3. Modify that `2` to a `3`
4. Save

You will then use our NodeJS scripts to fold the changes back in. Open a command-prompt in the cloned repository:

```bash
$ npm run embed
```

This process will edit `mod/StarWarsLegion.json`, by incorporating all of the `.lua` files (including your changes). If you ever need to do the reverse (extract Lua files from a JSON file), you can run `npm run extract`, instead.

### Coding Style

We have our own [coding style guide](https://github.com/swlegion/tts/wiki/Lua-Style-Guide) that informs contributors on various coding approaches. We may ask your to make minor edits to your contributions to conform with this style in order to have the final product look and feel more uniform.

You will also want to configure `git` to have some normalized white-space rules:

`git config core.whitespace trailing-space,space-before-tab,indent-with-non-tab`

... and then:

* On Windows only: `git config core.autocrlf false`

## Assets

If you are moving things around physically on the map, adding or removing assets, or otherwise manipulating the mod in ways that do not require changes to Lua scripting, you will open the mod directly, make changes, and then save the game (overriding the save file in `mod/StarWarsLegion.json`). See [testing](#testing-and-saving-in-tts) for details.

## Testing and Saving in TTS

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

# Proposing A Change

Once you have made changes to the mod you would like to move into the main repository (e.g. to be incorporated, or merged), you will create and send a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request):

The workflow advice below mirrors [GitHub's own guide](https://help.github.com/en/articles/fork-a-repo) and is well worth reading.

**1. Fork swlegion/tts on GitHub**

**2. Make a local clone of your fork**

   ```
   git clone git@github.com:my-account/tts.git
   cd tts
   ```

**3. Add swlegion/tts as a git remote**

   ```
   git remote add upstream https://github.com/swlegion/tts.git
   ```

**4. Create new branch in your clone**

   **Note:** _A branch should have one purpose. For example, "Fix bug X," or "Add feature Y". Multiple unrelated fixes and/or features should be isolated into separate branches._

   If you're working on a bug fix, create your branch from the oldest **supported** main release branch that contains the bug. See [Which Branch?](https://github.com/swlegion/tts/wiki/which-branch)

   ```
   git fetch upstream
   git checkout -b fix-broken-thing upstream/release-x
   ```
    
   If you're working on a feature (such as adding a newly-released unit), create your branch from the master branch.
   
   ```
   git fetch upstream
   git checkout -b add-cool-feature upstream/master
   ```

**5. Edit and commit changes to your branch**

   ```
   vim path/to/file1 path/to/file2
   git diff
   git add path/to/file1 path/to/file2
   git commit
   ```

   Write a short, descriptive commit title and a longer commit message if necessary.
   
   **Note:** If your change fixes a bug or implements a feature already filed in the issue tracker, be sure to [reference the issue number](https://help.github.com/en/articles/closing-issues-using-keywords) in the commit message body.
   
   ```
   Fix broken things in file1 and file2
   Fixes #1234
   ```

   If you get stuck, there are many introductory Git resources on http://help.github.com.

**6. Push your locally-committed changes to your GitHub fork**

   ```
   git push -u origin fix-broken-thing
   ```
	
   or
   
   ```
   git push -u origin add-cool-feature
   ```
	
   **Note:** You may want to rebase before pushing to work out any potential conflicts:
   
   ```
   git fetch origin
   git rebase origin/2016.11 fix-broken-thing
   git push -u origin fix-broken-thing
   ```
	
   or
   
   ```
   git fetch origin
   git rebase origin/master add-cool-feature
   git push -u origin add-cool-feature
   ```

**7. Find the branch on your GitHub fork**

    https://github.com/my-account/tts/branches/fix-broken-thing
	
**8. Open a new pull request**

   Click on Pull Request on the right near the top of the page,

   https://github.com/my-account/tts/pull/new/fix-broken-thing

   1. If your branch is a fix for a release branch, choose that as the base branch (e.g. 2016.11),

      https://github.com/my-account/tts/compare/tts:2016.11...fix-broken-thing

      If your branch is a feature, choose master as the base branch,

      https://github.com/my-account/tts/compare/tts:master...add-cool-feature

   1. Review that the proposed changes are what you expect

   1. Write a descriptive comment. Include links to related issues (e.g. 'Fixes #31337.') in the comment field.

   1. Click Create pull request.

**9. Project members will review your pull request and automated tests will run on it.**

   If you recognize any test failures as being related to your proposed changes or if a reviewer asks for modifications:

   1. Make the new changes in your local clone on the same local branch.

   1. Push the branch to GitHub again using the same commands as before.

   1. New and updated commits will be added to the pull request automatically.

   1. Feel free to add a comment to the discussion.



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
[LUA-EXTRACTOR]: https://github.com/KarateSnoopy/TTSLuaExtractor4