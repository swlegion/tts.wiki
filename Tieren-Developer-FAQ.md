_WIP: [From a video](https://drive.google.com/file/d/1Ea3M_L5-zULUVD2zAT75IomxfxxBawyI/view) he made for us._

_There is some additional context and commentary added the developer team below, so this is not all strictly from Tieren's video. We will keep this FAQ up until we are able to make enough other more specific Wiki pages and this FAQ page is no longer needed._

#### What is your workflow today for developing? A bunch of save files? Google drive?

Currently, Tieren just has a copy of all the relevant files on his desktop.

We will plan on [moving assets to this GitHub][52] over time.

[52]: https://github.com/swlegion/tts/issues/52

In terms of _development_, he uses Atom with the Tabletop Simulator Plugin, similar to [our proposed workflow][EDITING], opening the mod, saving the game, and then using Atom to load (and "save and play") the script files. In terms of _script structure_, there is no way (built-in to the TTS workflow) to organize anything hierarchically.

Starting at `Global.-1.ttslua`, Tieren has all of the data organized in an object-oriented fashion. Different objects don't have to be navigated in order to change these variables

For example, given `Director Orson Krennic`, information for his model, cards, and stats are stored across multiple different [tables][LUA-TABLES] in the `Global.-1.ttslua` file. In future refactoring, we might want to find out a way to consolidate all information about a specific card/unit.

[LUA-TABLES]: https://www.lua.org/pil/2.5.html

Here is `unitInfo`, which defines the different types of units in the game:

```lua
    unitInfo.directorOrsonKrennic = {}
    unitInfo.directorOrsonKrennic.commandType = "imperialCommander"
    unitInfo.directorOrsonKrennic.baseSize = "small"
    unitInfo.directorOrsonKrennic.fixedMove = false
    unitInfo.directorOrsonKrennic.selectedSpeed = 2
    unitInfo.directorOrsonKrennic.fixedArc = false
    unitInfo.directorOrsonKrennic.squadStatus = false
    unitInfo.directorOrsonKrennic.buttonHeight = 2
```

Here is `listBuilder`, which defines what command cards are available when a unit is in a list:

```lua
    listBuilder.commandCards.directorOrsonKrennic = {
        varName = "directorOrsonKrennic",
        cards = {"Voracious Ambition", "Deploy the Garrison", "Annihilation Looms"}
    }
```

Here is `templateMenu`, which defines what units are available for list-building (in this case, for `imperial`):

```lua
    templateMenu.imperial.commander[4] = {name = "Director Orson Krennic", varName = "directorOrsonKrennic"}
```

Here is `miniInfo`, which defines model information for Krennic.

```lua
    miniInfo.directorOrsonKrennic = {
        mesh = "http://cloud-3.steamusercontent.com/ugc/951848302305476013/77069645EC03E0F1C1DB10C2CE7EA85917E45404/",
        collider = "http://cloud-3.steamusercontent.com/ugc/785234540537095586/C31C1C750AB535B6816C9216B20609C554578249/",
        red = "http://cloud-3.steamusercontent.com/ugc/951848302305476130/772EEBD3EC49A7271C1C7647F817C51ED23DE3B2/",
        blue = "http://cloud-3.steamusercontent.com/ugc/951848302305476130/772EEBD3EC49A7271C1C7647F817C51ED23DE3B2/",
        scale = {1,1,1},
        name = "Director Orson Krennic"
    }
```

_Note that given that Krennic is a single model, this is a bit simpler. Something like `Shoretroopers` have a possible 6 different models (the leader, the 3 regular troopers, the extra or 5th trooper, and the heavy weapon)._

... and finally `cardInfo`, which defines how a card impacts which upgrades, points, and final models are spawned.

```lua
    cardInfo.unitCards.directorOrsonKrennic = {
        guid = "e1g2cgg61",
        ptCost = 90,
        availableUpgrades = {
            cardInfo.upgradeMenu.imperial.leadership,
            cardInfo.upgradeMenu.imperial.leadership,
            cardInfo.upgradeMenu.imperial.tech
        },
        miniInfo = {miniInfo.directorOrsonKrennic},
        tokenName = "Imperial Commander Command Token",
        fullName = "Director Orson Krennic",
        rank = "Commander"
    }
```

[EDITING]: https://github.com/swlegion/tts/wiki/Editing-the-Mod#requirements

It's worth mentioning that "Save & Play" _only_ updates the _scripts_ from the previously saved file, not the state of the table (new models, moved models, etc). To be able to update both, you'll need to save (and load) the game again (with the table in the state you want), load the scripts, edit the scripts, and _then_ use the "Save & Play" functionality to update the scripts.

#### How do you upload assets? Is there a batch mechanism, or is just one at a time?

_TBD_

#### How do you determine when static assets need to be updated or fixed (i.e. dead link)?

_TBD_

#### What is the advantage/purpose of assets as part of the mod versus uploaded assets?

_TBD_

#### How do you test the mod generally? Is there a testing plan of any sort already?

_TBD_

#### How do you edit scripts for things like the objective token stack?

A lot of the scripts are on the physical objects themselves, and not in `Global.-1.ttslua`, and are sometimes hidden:

![](https://user-images.githubusercontent.com/168174/65378147-915d5300-dc69-11e9-9f08-bac1dc9b1257.png)
![](https://user-images.githubusercontent.com/168174/65378148-91f5e980-dc69-11e9-8579-ad503f36a869.png)
![](https://user-images.githubusercontent.com/168174/65378149-91f5e980-dc69-11e9-9966-22782a9f82b6.png)

For example, the Red-Player list builder (the last of the three images above), has its own script:

```lua
-- RED LIST BUILDER.8708be.ttslua
function onLoad(save_state)
    self.interactable = false
    -- BUTTONS
    listBuilderOption1 = getObjectFromGUID("9ef6b1")
    listBuilderOption2 = getObjectFromGUID("5e6794")
    listBuilderOption3 = getObjectFromGUID("93647c")
    listBuilderOption4 = getObjectFromGUID("b1c973")

    listBuilderOption1Button = getObjectFromGUID("909b03")
    listBuilderOption2Button = getObjectFromGUID("1b5cc8")
    listBuilderOption3Button = getObjectFromGUID("a39e50")
    listBuilderOption4Button = getObjectFromGUID("1faf70")

    backButton = getObjectFromGUID("d323a0")

    dataDiskMount = getObjectFromGUID("ace9b9")

    colorZone = "red"

    -- INIT ...
```

Some of these objects are **not clickable** in the UI, due to the following setting:

```lua
    self.interactable = false
```

... to make them clickable, you can simply _comment out_ this line, and save the mod:

```lua
    -- After "Save & Play", you will be able to interact with this otherwise hidden object.
    -- self.interactable = false
```

##### Multi-stake models, like objective tokens

Objects with multiple states have a different script for each state. So for example, if you want to edit "State 2" for the objective token, you will need to create an objective token, move it to state 2, save the game, load the game, and then you are able to edit the scripts _for that state_. So to edit the script for objective tokens, which currently have 5 states, you need to do this five times (currently).

We should look into a way to have them all access/call into shared code, if possible.

#### How were elements like the “RED PLAYER WHITE DEFENSE DICE” button made?

See above question, which seems to mostly answer this type of hidden object/script.

Some of the scripts/objects, for example, are hidden _under_ the PC on the table, and are not actually used - they are just scripts that are placeholders/copied over to actual models as the game is setup. The other ones, like the aforementioned `RED PLAYER WHITE DEFENSE DICE` are attached the buttons themselves (and set as `self.interactable = false`, hence why it seems like they do not exist/can't be edited). 

It's worth mentioning a lot of the locked/hidden objects can use the `Gizmo -> Move` tool in order to move the object despite it being locked. There are a number of white (hidden) boxes, or scripting zones, that are also drawn around parts of the table - they are used to check what are _inside_ or _outside_ of the zones. For example, the die roller checks for dice _inside_ of the appropriate dice rolling zones (but not elsewhere in the game).

##### Unnamed Scripts

`.99f1c8.ttslua` is the _miniature_ script, and gets copied (and applied) to every miniature spawned. When spawned, it looks up (from the global layer) the underlying unit data (base size, etc) and spawns the appropriate models and applies the appropriate rules and scripts. 

`.a57c41.ttslua` is the _order token_ script, and gets copied (and applied) to every order token spawned. It ends up getting all the various commands (e.g. "spawn dodge token"), and receives enough information to know the type of unit it applies to (i.e. "Red Player Rebel Specialists").

`.ba9920.ttslua` is the list-building _template_ script. 

#### Until we all use GitHub, what is the best way for us to contribute and stay in sync?

_TBD_

#### How are community contributed content, such as maps or terrain, added to the mod?

_TBD_
