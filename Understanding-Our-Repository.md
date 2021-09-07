Our repository is in a messy state. We know it. However, we wanted to provide some quick tips on understanding how we've organized the mod:

* [`contrib`][]: We've been slowly moving out some data-aspects of the mod to a lightweight [JSON][] format.
* [`mod/schema`][]: Schema validations, mostly for the aforementioned `contrib` folder. Basically _"did you write this right?"_-checks.
* [`mod/src`][]: The actual mod source code (i.e. JSON, Lua, and XML). Most "coding" happens here.
* [`src`][] and [`tool`][]: Tooling source code, i.e. in [TypeScript][] for [NodeJS][].

[`contrib`]: https://github.com/swlegion/tts/tree/main/contrib
[`mod/schema`]: https://github.com/swlegion/tts/tree/main/mod/schema
[`mod/src`]: https://github.com/swlegion/tts/tree/main/mod/src
[`src`]: https://github.com/swlegion/tts/tree/main/src
[`tool`]:https://github.com/swlegion/tts/tree/main/tool

[json]: https://github.com/swlegion/tts/wiki/Glossary#json
[typescript]: https://github.com/swlegion/tts/wiki/Glossary#typescript
[nodejs]: https://github.com/swlegion/tts/wiki/Glossary#nodejs
