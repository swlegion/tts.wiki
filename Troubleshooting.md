Tabletop Simulator is a complex set of apps and scripts that can sometimes fail in spectacular and chaotic ways.

1. Check [general troubleshooting][] for Tabletop Simulator.
2. Read [common issues](#common-issues) below.
3. File a [new issue](https://github.com/swlegion/tts/issues/new/choose).
4. Reach out via the `#tts-bugs-and-feature-requests` channel on https://discord.gg/theswlegion.

[general troubleshooting]: https://kb.tabletopsimulator.com/getting-started/troubleshooting/

# Common Issues

* [Map assets appear missing or aren't working as expected](#map-assets-appear-missing-or-arent-working-as-expected)
* [Something else isn't loading](#something-else-isnt-loading)
* [Buttons aren't working](#buttons-arent-working)
* [A unit or card is not in the mod](#a-unit-or-card-is-not-in-the-mod)
* [Point cost of a unit or upgrade is not correct](#point-cost-of-a-unit-or-upgrade-is-not-correct)
* [I am able to create a list that is not legal](#i-am-able-to-create-a-list-that-is-not-legal)
* [Projected deployment zones or range rulers are not working](#projected-deployment-zones-or-range-rulers-are-not-working)
* [Switching colors causes problems in the mod](#switching-colors-causes-problems-in-the-mod)
* [Something does not work in VR](#something-does-not-work-in-vr)

## Map assets appear missing or aren't working as expected

The mod team doesn't own the mod assets, and often they are owned/uploaded by individuals in the community.

As a result, we lack the ability to intervene here and offer support. We recommend reaching out to the author(s) directly.

_For maps that are "included" in the mod, you can [contribute an updated/fixed map][upload_map]._

See also:
* [Our Philosophy](https://github.com/swlegion/tts/wiki/Our-Philosophy)

[upload_map]: https://github.com/swlegion/tts/tree/main/contrib/maps

## Something else isn't loading

For reasons, cached files can often become corrupt or out of date: try _clearing the TTS cache_.

1. [Disable and re-enable mod caching](#fix-caching)
2. Make sure [**Mod Threading** is enabled](#fix-threading). It's **required** to make parts of the mod work.
3. If the problem persists, please [reach out][reach_out].

[reach_out]: https://github.com/swlegion/tts/wiki/Contact

## Buttons aren't working

This is a sort of generic/transient error that is almost always not resolvable by the mod team.

To the best of our ability, we'd recommend, in the following order:
* Restarting TTS
* Try [fixing the cache](#fix-caches) and make sure [threading is enabled](#fix-threading).
* Checking for occurrences of scary red error text (you can report those issues to us!)
* Checking you have a stable high-speed internet connection
* Checking your system is not overloaded and is reasonably modern
* Try uninstalling/reinstalling TTS
* Trying to use a Windows PC when possible. Mac and Linux tends to have more issues.
* [Reporting the issue][tts_feedback] directly to the actual TTS team

[tts_feedback]: https://tabletopsimulator.nolt.io/

## A unit or card is not in the mod

Unfortunately this mod is community/volunteer driven, and we can't make any guarantees about specific cards or units being available.

See also:
* [Our Roadmap](https://github.com/swlegion/tts/wiki/Roadmap)
* [Our Philosophy](https://github.com/swlegion/tts/wiki/Our-Philosophy)
* [Adding Cards](https://github.com/swlegion/tts/wiki/Adding-Cards)
* [Adding Minis](https://github.com/swlegion/tts/wiki/Adding-Minis)

## Point cost of a unit or upgrade is not correct

Unfortunately this mod is community/volunteer driven, and we can't make any guarantees about keeping points up to date.

See also:
* [Our Roadmap](https://github.com/swlegion/tts/wiki/Roadmap)
* [Our Philosophy](https://github.com/swlegion/tts/wiki/Our-Philosophy)
* [Adding Cards](https://github.com/swlegion/tts/wiki/Adding-Cards)

## I am able to create a list that is not legal

We are unable to completely guarantee that lists created are legal, as rules are constantly changing, and some users will want to create non-competitive lists for a variety of reasons (scenarios, testing, etc). The best way to do this is use [one][1] [of][2] [the][3] [many][4] list builders out there, and try to help them out a 🍺 or ☕ if you can afford to do so.

[1]: https://legion-hq.herokuapp.com/
[2]: https://tabletopadmiral.com/legion/empire/c08
[3]: https://github.com/BSData/star-wars-legion
[4]: http://prophetstudios.com/mobile-apps/legion-army-list-builder/

Due to this, **we don't accept bug issues about points** and encourage sending a pull/change request instead.

See also:
* [Our Roadmap](https://github.com/swlegion/tts/wiki/Roadmap)
* [Our Philosophy](https://github.com/swlegion/tts/wiki/Our-Philosophy)
* [Adding Cards](https://github.com/swlegion/tts/wiki/Adding-Cards)

## The point total does not include discounts

Discounts such as the `JT-12 Jetpack` on `Clone Captain Rex`, or `Jyn's SE-14 Blaster` are not implemented.

See also:
* [I am able to create a list that is not legal](#i-am-able-to-create-a-list-that-is-not-legal)
* [Our Roadmap](https://github.com/swlegion/tts/wiki/Roadmap)
* [Our Philosophy](https://github.com/swlegion/tts/wiki/Our-Philosophy)

## Projected deployment zones or range rulers are not working

There are multiple possible issues here, each with a different resolution.

1. **Does this issue only happen on a particular map?**
    * You'll need to [reach out to the map author directly](#map-assets-appear-missing-or-arent-working-as-expected).
    * You can point them to our [adding maps](adding_maps) page for some instructions on creating maps that work with our projectors.

2. **Does this issue occur on _every_ map?**
    * Make sure you have [threading enabled](#fixing-threading).

[adding_maps]: https://github.com/swlegion/tts/wiki/Adding-Maps

## Switching colors causes problems in the mod

Currently we would recommend you do _not_ do this, there are known bugs that are difficult to address.

Instead, consider figuring out who is blue/red player prior to starting the match, and choose sides accordingly.

## Something does not work in VR

We don't have access to a VR headset to implement this properly.

See also:
* [Our Roadmap](https://github.com/swlegion/tts/wiki/Roadmap)
* [Our Philosophy](https://github.com/swlegion/tts/wiki/Our-Philosophy)

# Guides

## Fix Caches

1. Open TTS, Menu > Configration, and un-check "Mod Caching":

    ![Menu](https://user-images.githubusercontent.com/168174/132264201-1406ebf9-3ad5-47c6-9c10-3ee2530461f4.png)

    ![Configuration](https://user-images.githubusercontent.com/168174/132264211-fdd548bd-f881-4398-a0a2-3d38dadbc678.png)

    ![Mod Caching](https://user-images.githubusercontent.com/168174/132264220-bbddda7f-38ce-4aed-a8fa-db2bf5d5e71f.png)

2. **Reload the mod**. It's recommended to re-check "Mod Caching" when the problem is resolved.

## Fix Threading

1. Open TTS, Menu > Configuration, and make sure "Mod Threading" is enabled. It's **required** for this mod.

    ![Mod Threading](https://user-images.githubusercontent.com/168174/132273254-77c3762e-b46c-4634-ab6c-02c463c96046.png)

2. **Windows Only**: Try closing TTS entirely, and reinstall the Microsoft Visual C++ Runtime:

    https://www.microsoft.com/en-us/download/confirmation.aspx?id=30679
