_This page is currently a draft, and is not guaranteed to be correct or up to date._

Contributions to the mod are welcome! The goal here is to make contributions clear, make sure there is a trail for where the code has come from, and most importantly, to give credit where credit is due!

# Getting Started

To _contribute_ changes to the mod (i.e. not just [local edits][0]), you must install additional tools to be able to _checkout_ a _copy_ (called a "fork") of this project, make edits, and then send them for review to be merged back into the project, and later released to the general public.

If this is your first time ever using tools like "Git" or "GitHub", you may be interested in this [GitHub help article][1].

[0]: https://github.com/swlegion/tts/wiki/Editing-the-Mod
[1]: https://help.github.com/en/articles/set-up-git

## Installation

* Install [Git][2]. Optionally, the [Github Desktop Client][3] can be useful.
* Install [NodeJS](https://nodejs.org/en/download/).
* Create a [GithHub Account][4].
* `Fork` this repository, and then `Clone` to your computer.
* Open a terminal, navigate to the new directory, and configure the developer environment:

```bash
$ cd tts
$ npm install
```

[2]: https://git-scm.com/
[3]: https://desktop.github.com/
[4]: https://github.com/join

## Coding Style

We have our own [coding style guide](https://github.com/swlegion/tts/wiki/Lua-Style-Guide) that informs contributors on various coding approaches. We may ask your to make minor edits to your contributions to conform with this style in order to have the final product look and feel more uniform.

You will also want to configure `git` to have some normalized white-space rules:

`git config --global core.whitespace trailing-space,space-before-tab,indent-with-non-tab`

... and then:

* Windows: `git config --global core.autocrlf true`
* Mac or Linux: `git config --global core.autocrlf input`

# Sending a GitHub Pull Request
Sending pull requests on GitHub is the preferred method for receiving contributions. The workflow advice below mirrors [GitHub's own guide](https://help.github.com/en/articles/fork-a-repo) and is well worth reading.

**1. Fork swlegion/tts on GitHub**

**2. Make a local clone of your fork**

   ```
   git clone git@github.com:my-account/tts.git
   cd tts
   ```

**3. Add swlegion/tts as a git remote**

   ```
   git remote add origin https://github.com/swlegion/tts.git
   ```

**4. Create new branch in your clone**

   **Note:** _A branch should have one purpose. For example, "Fix bug X," or "Add feature Y". Multiple unrelated fixes and/or features should be isolated into separate branches._

   If you're working on a bug fix, create your branch from the oldest **supported** main release branch that contains the bug. See [Which Branch?](https://github.com/swlegion/tts/wiki/which-branch)

   ```
   git fetch origin
   git checkout -b fix-broken-thing origin/release-x
   ```
    
   If you're working on a feature, create your branch from the develop branch.
   
   ```
   git fetch origin
   git checkout -b add-cool-feature origin/develop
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


# Source Control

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
[LUA-EXTRACTOR]: https://github.com/KarateSnoopy/TTSLuaExtractor4