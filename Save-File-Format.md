Saved files (and the mod by result, which is just a save file), is stored in a [`JSON`][JSON] format.

The relevant parts we most care about is the `LuaScript`, `LuaScriptState`, and `XmlUI` properties of some of the embedded elements inside the JSON. When [editing the mod](https://github.com/swlegion/tts/wiki/Editing-the-Mod), we care about adding or updating elements, including the scripts and UI they might use.

# Example JSON

```json
{
  "SaveName": "STAR WARS LEGION",
  "GameMode": "STAR WARS LEGION",
  "XmlUI": "<Panel></Panel>",
  "LuaScript": "-- The main (global) script",
  "LuaScriptState": "--Serialized intermediate state",

  "ObjectStates": [
    {
      "GUID": "...",
      "Name": "NameOfObject",
      "Nickname": "Optional Nickname",
      "XmlUI": "...",
      "LuaScript": "...",
      "LuaScriptState": "...",

      "ContainedObjects": [

      ]
    }
  ]
}
```

## GUID

A unique ID generated for every entity in the save file. It is possible to lookup (and refer to) objects by GUID.

## Name & Nickname

While `Name` is often auto-generated (i.e. `CUSTOM_MODEL`), `Nickname` is used to give a human-readable name.

## LuaScript & LuaScriptState

The embedded `LuaScript` runs automatically, and when saved, `LuaScriptState` can store intermediate state.

## XML

TBD.

## Child Objects

It is possible for an object to have two types of child objects, a `ContainedObject`, and `State`.

A `ContainedObject` is an object _inside_ of the object:

```json
{
  "GUID": "...",
  "ContainedObjects": [
    {
      "Name": "Custom_Model_Bag",
    }
  ]
}
```

A `State` is a different state an object can transition to, often with its own `LuaScript`:

```json
{
  "GUID": "...",
  "States": {
    "2": {
      "Name": "Custom_Model"
    },
    "3": {
      "Name": "Custom_Model"
    }
  }
}
```

The object itself is considered state `1` (Lua starts at index `1`), and `2` and upwards is stored in `States`.

[JSON]: https://www.json.org/

# References

* [Save File Format](https://kb.tabletopsimulator.com/custom-content/save-file-format/)