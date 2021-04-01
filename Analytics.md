Our mod uses [Google Analytics][1] to track usage, latency, and exceptions.

We use a custom Lua-implemented version of the [collection protocol][2].

[1]: https://analytics.google.com/
[2]: https://developers.google.com/analytics/devguides/collection/protocol/v1/devguide

> Are you a **contributor**? To request access, please [contact us](https://github.com/swlegion/tts/wiki/FAQ#how-may-i-contact-you).

## Usage

### Log an event

```lua
#include !/Analytics

-- Required arguments
ga_event("category", "action")

-- Optional arguments
ga_event("category", "action", "label", "value")
```

### Log a "screen" view

```lua
#include !/Analytics

ga_view("featured_maps")
```

### Log a "timing"

```lua
#include !/Analytics

ga_timing("category", "variable", "time", "label")
```

### Log an exception

```lua
#include !/Analytics

-- Non-fatal exception
ga_exception("description")

-- Fatal exception
ga_exception("description", true)
```