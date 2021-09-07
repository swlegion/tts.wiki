Maybe you're a new member of the team, or someone working with us. Take a minute to understand our values and philosophy:

# Core Values

The following values guide our team and development. If you're unsure about anything, these values likely apply:

1. **Player First**.

    We're happy to partner with a number of community organizations, but our first and most important user is the player.
2. **Easy and Intuitive**.

    There are always the "best" way to do so something, but we want our mod to be accessible the vast majority of players.
3. **Do The Hard Thing Too**.

    When forced to pick between a "quick fix" or a "long and hard refactor", we do both.
4. [**The Rule of Cool**](https://geekandsundry.com/game-master-tips-with-matt-mercer-rule-of-cool/).

    We are willing to suspend "hyper realistic" mechanics in the name of a more enjoyable and smoother gaming experience.

# Transparency

The mod is an open source project, in the full senses of the word: we are open to ideas, we are open to contributions, our code and our roadmap are open, our priorities are open, and our team is made of unpaid volunteers across the community and the world. We're always happy to grow our team and to welcome anyone to join the team.

In fact, it's a long-term goal of the current team to slowly do _less_ work over time and get more of the community directly involved!

# Maintaining Quality

A mediocre mod will not be the best way to support players and the community, so we build processes and standards to maintain high levels of quality.

This manifests in various ways:
* We are _feature_ driven, not _date-driven_. We do not plan work based on deadlines or external marketing/releases.
* We sometimes announce new features that are not yet broadly available and might even be reverted or removed if they cannot meet a high quality bar.
* We sometimes gate unstable features and don't expose them to the general player base.
* We have a strict [release policy](https://github.com/swlegion/tts/wiki/Release).

# Unreleased Units/Cards

As of 2020-03-25, our official policy is **no leaked content added to the mod** and **no exceptions**.

That means that, unless the content comes from an official preview (or full merchandise release), it will not be added under any circumstances.

# Player Agency

Table-top miniatures games provide lots of ownership (agency) granted to a player:

* List-building
* Selecting optimal table sides and battle cards
* Deployment
* Tactics

One thing that potentially differentiates a game on Tabletop Simulator from IRL (in real life) is the ability to add more contextual information and varying degrees of automation to make harder tasks easier and to make easier tasks trivial. One example is the ability to automatically "pick up" all order tokens at the end of the round - it's pretty indisputable this isn't part of the game and automating that task is beneficial for everyone.

That being said, there is going to be disagreement on exactly what constitutes a player agency decision - for example, should we warn or give a much more apparent indication of moving within the range of a _standby_-able unit or within the range of an objective? This wiki page hopes to better constitute that discussion.

## Non-Skill Routines

**Decision: Automate where possible**

When something is constituted as "non-skill", that means there is no player agency involved at all in how to do something. Where possible, we should provide automation to remove or significantly reduce the amount of effort needed.

Examples include (but are not limited to):

* Shuffling cards
* Collecting all order tokens and green tokens at the end of the round

## Mandatory Actions

**Decision: Automatically give contextual help or hints where possible**

When something is constituted as "mandatory" (i.e. you must do X), but requires player input, we should try to offer contextual help/hints, and instruct the user to do something (or link to the appropriate part of the rule-book for details), but _we do not enforce game state_ - that would not only complicate the mod, but it would decrease the ability to make player and judge calls that alter game state, and custom scenarios/homebrew that do not follow the standard game rules.

Examples include (but are not limited to):

* Enforcing legal list building requirements
* Setting up objectives/conditions at the start of a game
* Remembering to assign a _Bounty_ token

## Low-Skill Actions

**Decision: Give contextual help or hints when prompted by the player.**

_Low_, or _objective_-skill (e.g. where there is an objectively "correct" result, or at least a guarantee of a result getting the intended affect) actions are more complicated. These are actions or tasks where you are trying to guarantee a result, and in IRL scenarios would likely ask your opponent. In the cases, where possible, we will offer contextual help or hints when the player _asks_ for help.

In general, we should seek to _speed up gameplay_, but not _impact_ gameplay.

Examples include (but are not limited to):

* Performing a valid move (distance-wise, not accounting for terrain/vehicles)
* Getting within/exact/outside of range X of another unit or token
* Checking LOS to/from a unit to another unit
* Provide automatic or guided coherence

## High-Skill Actions

**Decision: Do not assist.**

Any high-skill, subjective, or gameplay mechanic that does not rely on a guaranteed result is considered out of bounds of the mod to do or offer assistance. We don't want to automatically play the game for you, or to impact how you play the game aside from the tools you'd normally have available.

Examples include (but are not limited to):

* Hinting what unit to activate or attack (based on a heuristic or otherwise).
* Automatically re-rolling dice or offering live statistics on dice probabilities.

### Addendum: Practice Mode

One addendum is we could add a future _Practice_ mode, which enables, for non-competitive events or practice games, a series of enhanced assists for improving your game or learning the gamer better. When this mode is enabled (and it should be obvious to all players), we do not need to abide by the agency restrictions above.