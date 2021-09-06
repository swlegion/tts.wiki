# Frequently Asked Questions

## How do I play in Skirmish mode?

We don't currently have a fully supported Skirmish mode; though the _beta_ mod has some `3x3` maps:

![Featured > Skirmish](https://user-images.githubusercontent.com/168174/104960066-5f0c5480-5988-11eb-9213-bcb0f669775f.png)

You can [turn on the grid](http://berserk-games.com/knowledgebase/setting-up-grids/) to make it easy to visualize a `3x3` play space on an existing mat, and the Skirmish battle cards and ruleset are available for reference on the sides of the table (the cards are in a bag in the top right corner, the ruleset is a PDF in the bottom right):

![Location of Cards](https://user-images.githubusercontent.com/168174/104960127-79dec900-5988-11eb-8f77-6349bb7bda00.png)

## When is `X` coming to the mod?

Tomorrow. Next Week. Never.

In reality, we don't have dedicated staffing to this project - we are entirely unpaid volunteers, and it can take a surprising amount of time to find a combination of scanned cards (or photoshop temporary stand-ins), models, and encode the data into the mod, test the mod, and release it to the general public. In addition, there is fairly significant but not obvious technical debt that can make otherwise trivial looking changes (like adding another unit) take a long time.

The best way you can get your favorite unit or upgrade in the mod is to volunteer and provide scans (or photoshopped mocks) and/or 3D models for us to use.

The next best way is to be patient, continuously asking _when is X coming_ has no impact on the date.

### Unreleased Units and Cards

As of 2020-03-25, our official policy is _no_ leaked content added to the mod.

That means that, unless the content comes from an official preview (or full merchandise release), it will not be added under any circumstances.

## Switching colors causes problems in the mod

Currently we would recommend you do *not* do this, there are known bugs that are difficult to address.

Instead, consider figuring out who is blue/red player prior to starting the match, and choose sides accordingly.

## Something does not work in VR

We don't have access to a VR headset to implement this properly. 

Feel free to [reach out](#how-may-i-contact-you) if you can gift us one!

## I am able to create a list that is not legal

We are unable to completely guarantee that lists created are legal, as rules are constantly changing, and some users will want to create non-competitive lists for a variety of reasons (scenarios, testing, etc). The best way to do this is use [one][1] [of][2] [the][3] [many][4] list builders out there, and try to help them out a 🍺 or ☕ if you can afford to do so.

[1]: https://legion-hq.herokuapp.com/
[2]: https://tabletopadmiral.com/legion/empire/c08
[3]: https://github.com/BSData/star-wars-legion
[4]: http://prophetstudios.com/mobile-apps/legion-army-list-builder/

Due to this, **we don't accept bug issues about points** and encourage sending a pull/change request instead.

## The point total does not include discounts

Discounts such as the `JT-12 Jetpack` on `Clone Captain Rex`, or `Jyn's SE-14 Blaster` are not implemented.

See [I am able to create a list that is not legal](#i-am-able-to-create-a-list-that-is-not-legal) for details.

## Some cards seem out of date (points, errata, etc)

We don't have the resources to continuously acquire cards as they are changed.

If you have an alternative card that is correct or can get one please [reach out to us](#how-may-i-contact-you).

## Some maps have asset errors

tl;dr: We lack the capability to find and restore maps or assets that have broken URLs.

Maps that were originally contributed to the mod often have URLs hosted by 3rd parties that are removed or taken down. Tabletop Simulator does not have the capability for us to track and restore these. We recommend instead finding and using map packs that are updated such as [Invader League Season 5](https://steamcommunity.com/sharedfiles/filedetails/?id=2068525979).

## What terrain objects aren't fully supported by the mod?

As of TTS v13.0 importing any Custom Model using a `.png` texture causes TTS to render that Custom Model with an Unlit Cutout shader, which **does not support Projectors**.

This means any Custom Model with a `.png` texture won't work for Grid Projection or Legion's Custom Deployment Zone Projectors.

**How should you solve this in your maps?**

1. Try using a `.jpg` texture instead (this will not support transparency, and might make your model look ugly if its not designed for this).
2. Create a Custom `AssetBundle` for your terrain feature instead: https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/

You can use a Standard Cutout Shader as your material, or write a custom shader that does not IgnoreProjectors.

> **NOTE**: Custom shaders require more GPU performance to draw, so don't make a map full of these things.

## Clearing the TTS Cache

In TTS, Menu > Configuration and un-check "Mod Caching", then reload the mod this will re-download all assets from the internet instead of the cache folder. Re-check "Mod Chaching" when done.

## I have to disable "Mod Threading". Help?

Mod Threading is currently **required** for the mod to function.

Many users have reported getting it to work again by using a repair installation of Visual C++:
https://www.microsoft.com/en-us/download/confirmation.aspx?id=30679

## Can I help you/get help doing translations of the mod to another language?

No, unfortunately. We have a very small team of unpaid volunteers, and the mod makes up _thousands_ of hours of combined work. It would be non-trivial to add or support translations. Additionally, we cannot help with any sort of custom scripting or related work.

## How may I contact you?

If you're feeling up to it, [file an issue](https://github.com/swlegion/tts/issues). Another option is using the `#tts-bugs-and-feature-requests` channel on [discord.gg/theswlegion](https://discord.gg/theswlegion).