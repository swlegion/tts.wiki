Lua Style Guide
---

* [Formatting](#formatting)
* [Style](#style)
* [Usage](#usage)
  * [Prefer `require` to `#include`](#prefer-require-to-include)
  * [Prefer tilde equals `~=` to bang equals `!=`](#prefer-tilde-equals--to-bang-equals-)
  * [Prefer `if <var>` to `if <var> ~= nil`](#prefer-if-var-to-if-var--nil)
* [Design](#design)

# Formatting

# Style

# Usage

## Prefer `require` to `#include`

**DON'T**                         | **DO**
--------------------------------- | ---------------------------------
`#include !/some/file`            | `require('!/some/file')`

Before [`tts-expander v0.1.4`][tts-expander-v0.1.4], only `#include` was supported.

Using `require` means that standard Lua editors/formatters understand the syntax.

[tts-expander-v0.1.4]: https://github.com/matanlurey/tts-expander/commit/b433d0051363bbd5829a94a3afdfbbfae762191a

## Prefer tilde equals `~=` to bang equals `!=`

**DON'T**                         | **DO**
--------------------------------- | ---------------------------------
`if someObj != nil`               | `if someObj ~= nil`

While some Lua engines, including TTS, support `!=`, `~=` is more universally accepted.

Reference: <http://www.lua.org/manual/5.2/manual.html#3.4.3>

## Prefer `if <var>` to `if <var> ~= nil`

**DON'T**                         | **DO**
--------------------------------- | ---------------------------------
`if someObj ~= nil`               | `if someObj`

If you want to test if an object exists, and it's possible to rely on truthy-ness, prefer `if someObj` to `if someObj ~= nil`.

Caveat for if you have a variable that is non-`nil` but you explicitly want to only test for `nil`:

```lua
-- OK.
if minis ~= nil then
  if type(minis) == 'number' then
    -- process as number
  else
    -- process as array
  end
end
```

# Design

TBD.