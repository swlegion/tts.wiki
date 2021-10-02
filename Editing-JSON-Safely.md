[JSON][] is used as a lightweight and mostly human readable/editable format for various formats in the TTS Mod.

While JSON can be edited with any simple text editor, when editing anything non-trivial, or adding new content from scratch, a text editor that understands the format and can give real-time guidance (auto-complete, warnings, syntax errors) can be a huge benefit.

# Using Visual Studio Code

Our recommendation is to use [Visual Studio Code][].

You can [fork][] the repository, and then open up a file, such as [`contrib/cards/official.json`][cards].

Because of pre-configured [JSON Schema][], you will get warnings/errors/suggestions while editing the file:

![Example Workflow](https://user-images.githubusercontent.com/168174/135698956-acf5021f-0786-4f38-bcac-e406fc65efc5.gif)

[cards]: https://github.com/swlegion/tts/blob/main/contrib/cards/official.json
[fork]: ...
[Visual Studio Code]: https://code.visualstudio.com/
[JSON]: https://github.com/swlegion/tts/wiki/Glossary#json
[JSON Schema]: https://json-schema.org/