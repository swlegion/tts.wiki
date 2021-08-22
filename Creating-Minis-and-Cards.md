## Requirements
* A 3D modelling program (Blender 2.79b will be used in this wiki, but any other program that exports .obj files works)
* Image editing program (Photoshop)
* Source Models

Blender Armature file with 27mm base: (To upload)
50mm base: (To upload)
70mm base: (To upload)
100mm base: (To upload)
TX-225 Tank base: (To upload)
AAT Battle Tank base: (To upload)

Base texture:

You can refer to a video tutorial here: https://www.youtube.com/watch?v=ufuwtyAChjA&feature=youtu.be

Note: This  wiki will not be a tutorial on how to use blender, a knowledge of how to use a 3D modelling program is required.

## Creating the model

### Final Model Specifications
* An .obj file with a single .jpg texture file. (NOTE: TTS imposes a 20k polygon limit on .obj files.)
* Optionally, instead a .3dunity asset bundle exported from a Unity project that complies with [TTS's Unity requirements](https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/).
  * The base mesh should be used as the collider.
* The base should be a separate mesh from the rest of the model. All other meshes should be parented to the base. (This ensures that the tint function within TTS works as expected.)
* The origin of the model must be at the bottom center of the base.
* The "front" of the model should be oriented along the -Z axis.

### General Procedure

Most of the models in the models are 3D models found from various sources. First you would need a 3D model of the mini you want to import. In this example, we'll be using General Grievous, but the steps would be the same for any other model.

You'll need a 3D model of Grievous and it's UV texture file.

![Grievous 3D model](https://i.imgur.com/UoQNNxm.png)
![](https://i.imgur.com/s5x9Iw6.jpg)

Open up Blender, open up the Armature file with the mini base. A hoth trooper is included in for height reference. Import Grievous in as well. 

![](https://i.imgur.com/w8TCauc.png)

Scale Grievous to the correct size. Grievous is 2.16m, so assuming that the Hoth trooper is 1.7m, we can scale it about 1.3 times larger than the Hoth trooper to get its correct scale.

Next get rid of the hoth trooper, and then you can begin rigging the model to the armature. This wiki will not go through the process of rigging, but you can find a rigging tutorial [here](https://www.youtube.com/watch?v=cGvalWG8HBU&t=460s)

![](https://i.imgur.com/uhQ4OJm.png)

Once Grievous is rigged (I added extra bones for Grievous' extra arms), you can start to pose Grievous. Make sure you pose the model similar to FFG's offical minis, as its size and pose will affect gameplay. For Grievous, I also found a lightsaber 3D model and added it.

![](https://i.imgur.com/IXmuEQN.png)

Once you've finished posing the model. The next step is to fatten the model. This is because the proportions of the FFG minis are fatter so that it looks better on the tabletop. The mod strives to follow this same aesthetic.
This can be done in blender by simply using the Shrink/Fatten tool in edit mode. Usually, I would fatten everything except for the Mini's head and hands, but then scale up the mini's heads and hands separately. This is so that the features of the head doesn't get distorted.

![](https://i.imgur.com/YDI1SyT.png)
![](https://i.imgur.com/IZCvuOj.png)

Next you gotta create the UV Texture image. TTS uses only a single image file, so you have to consolidate all its textures into a single file. I used photoshop to put Grievous', the base and the lightsaber textures into one image. The mod tries to be as lightweight as possible in terms of file size, so try and make this texture file smaller than 500kb. For trooper minis, i try to keep it at 200kb, but for larger models you can afford to have larger files.

![](https://i.imgur.com/xP22TgZ.jpg)

Next is to UV map all the textures of the mini to this single new UV Texture file. When a player changes a mini's tint in TTS, it is only the base that changes. So the base texture is white so that it can change tint accurately. Make sure the base's side faces are mapped to the grey in the base texture file.

![](https://i.imgur.com/34ojuaV.png)
![](https://i.imgur.com/djWUi8Q.png)

Last step is to organise all the objects in the scene viewer so everything is a child object of the base model. This is because if there are multiple object groups in the exported .obj file, TTS will only change the tint of the first obj group when a player clicks to change its tint. By putting everything else as a child object of the base model, this ensures that the base model is the first object in the .obj file.

This doesn't work in Blender 2.8, but you can get around this by making sure that the base model is the first object imported in. You can also just select all the models except for the base, duplicate it, and delete the original copies. This instantly makes the base model the "oldest" model created.

![](https://i.imgur.com/7TIl9GE.png)

Lastly, export the model to the .obj format, making sure that the triangulate faces option is checked. Then check the size of the .obj file and make sure it's under 500kb if possible. TTS has problems with models above 2mb sometimes. If it's too big, you can apply the decimate modifier to reduce the number of faces.

Lastly, upload into github's repository. Upload the .obj file and the texture file into the Github repository (decaf how do i do this?)

## Creating cards
Use an image editing program to put the card images into rows and columns. Make sure the height and width of each card is identical as TTS will slice the cardsheets into different cards.
You can have a minimum of 2 rows and 2 columns, and a maximum of 7 rows and 10 columns. 

![](https://i.imgur.com/9lktgjn.png)
![](https://i.imgur.com/z6oWW34.jpg)

The optimal size for the cards are as follows:
* Upgrades: 270x418
* Commands: 300x418
* Units: 418x300

Due to the lighting in TTS being abit too bright, the brightness of the cards have to be reduced by 25%. I use a curves filter shown below. 

![](https://i.imgur.com/1T9JAx8.png)

Once you have your cards, upload them into github's repository (Decaf attn please).

Go to Objects > Component > Custom > Deck.
Enter the card faces image into face field, back images to the back field and set its correct number rows and columns of the cards using the width and height slider. 

If you are importing cards with different backs, select the unique backs option.

The back card image for command cards are located here:
[http://cloud-3.steamusercontent.com/ugc/923676470468121470/B601C237FC093688B758499B99CC87FDFE2FDD0F/](http://cloud-3.steamusercontent.com/ugc/923676470468121470/B601C237FC093688B758499B99CC87FDFE2FDD0F/)

Once you've imported the cards, name each of the cards. Make sure the card names are accurate as they would be referred to via the code. Make sure the cards are properly capitalised as well. 

Next open up the legion mod. Use the gizmo tool, located on the left toolbar to move the screen away. This is where all the cards and maps are stashed. 

![](https://i.imgur.com/ZWBRm0b.png)

Lastly, put the newly imported cards into the respective command, unit and upgrade decks. These decks will be searched whenever a code references a card.

## Entering unit data
The last step is to enter all the unit data with the new cards and models.

### Mini info
Begin by adding any info related physical minis, as this will be referenced later. Remember the name that you use for the variable `miniInfo.VARNAME`. Inside of `include/data/MiniInfo.ttslua`, use the following as a template:

**If using a standard object:**
```
miniInfo.generalGrievous = {
  mesh = "http://cloud-3.steamusercontent.com/ugc/785234780869167436/AAA2C61A17BB43F2673AF16D30BD0478B9AAAD2A/",
  collider = _BASE_COLLIDERS.small,
  diffuse = "http://cloud-3.steamusercontent.com/ugc/785234780869167571/EF86CBDA5F361282AD077D61FA81ABF0FEE061A0/",
  name = "General Grievous", -- the text to display when hovering over the mini
  -- leader = true -- used on upgrade minis that have the Leader keyword. Not used in this case
}
```
This code contains the URLs for the uploaded 3D model. Mesh refers to the 3D model URL, Collider refers to the collider model URL and diffuse refers to the UV Texture image for the model for both red and blue player.

**If using a Unity asset bundle:**
```
miniInfo.generalGrievous = {
  type = "assetbundle",
  assetbundle = "[STEAM CLOUD URL]",
  assetbundle_secondary = "[STEAM CLOUD URL]",
  name = "General Grievous" -- the text to display when hovering over the mini
  -- leader = true -- used on upgrade minis that have the Leader keyword. Not used in this case
}
```
`assetbundle` refers to the main asset bundle URL, `assetbundle_secondary` refers to the secondary asset bundle. Secondary asset bundles are typically used as containers for the materials of multi-mini units. The models will share the information in this asset bundle, thereby reducing the resource load on the user's computer. Single-mini units can set the secondary asset bundle to an empty string.

### Unit info
Inside of `includes/data/CardInfo.ttslua`, use the following as a template to add a new unit entry:
```
UnitClass:create({
  -- required fields
  name = "General Grievous Sinister Cyborg",
  miniInfo = { miniInfo.generalGrievous },
  rank = "Commander",
  faction = "separatist",

  -- optional fields
  displayName = "General Grievous", -- defaults to nil. Helpful for displaying otherwise long names
  upgradeSlots = {"command", "command", "training", "armament"}, -- defaults to nil
  points = 170, -- defaults to 0
  type = "trooper", -- defaults to "trooper"
  baseSize = "small", -- defaults to "small"
  selectedSpeed = 2, -- defaults to 2
  buttonHeight = 2, -- defaults to 2
  requiredUpgrades = nil -- defaults to nil. Used for Flaw cards and the Equip keyword
  strafeMove = nil -- defaults to nil. Set to true if this unit can perform the Strafe action
})
```

### Command cards
If this unit has command cards, add an entry to `includes/data/ListBuilder.ttslua`:
```
listBuilder.commandCards["general grievous sinister cyborg"]= {
  cards = {"Trained in Your Jedi Arts","Supreme Commander","Crush Them!"}
}
```
The variables in the cards field are entered in order of number of pips. The index of table must be a string composed of the unit's name and subtitle exactly as written on the official unit card, including any punctuation, preferably all lower-case.

If a unit has flaw cards, do not add them here. Treat them as upgrades instead (see below).


### Upgrade Card info
Grievous has his DT-57 Annihilator, so we enter the data for his card.
Inside `includes/data/CardInfo.ttslua`, add an entry to the `CardInfoDB.upgradeCards` table. Use the following as a template:

```
{
  -- required fields
  name = 'DT-57 "Annihilator"', -- must match the official card name exactly
  type = "armament",
  ptCost = 12,

  -- optional fields
  restrictions = { units = {"general grievous sinister cyborg"} } -- useful for cards that have various restrictions
  miniInfo = miniInfo.VARNAME, -- not used in this case
}
```

Valid options for `restrictions` include:
* `alignment` - a table of alignments ('light', 'dark') that may equip this upgrade
* `disallowedType` - a table of unit types that cannot equip this upgrade
* `rank` - a table of unit ranks that may equip this upgrade
* `type` - a table of unit types that that may equip this upgrade
* `units` - a table of units that may equip this upgrade
* `upgradeSlot` - a table of other upgrade slots that a unit must have in order to equip this upgrade

If a unit has flaw cards, they should be added here with `type = "flaw"`. Also add the card as a required upgrade in the unit info.
***

If all the data is correctly entered, it should show up in the army builder and eligible for spawning!