# Dxcufgb's Linguistic Chat

Adds a **Speaking** dropdown above the chat box. Pick one of the languages your character knows and your message is sent in that language (leave it on **Common (plain)** to chat normally). Characters who know the language read it; everyone else sees fantasy-sounding gibberish.

| | |
| --- | --- |
| **Foundry VTT** | v13 |
| **Game systems** | Any; D&D 5e and Pathfinder 2e get their language lists automatically |
| **Tested with** | dnd5e 5.2.5 |
| **External services** | None: the gibberish is made offline |
| **Latest release** | [Releases](https://github.com/dxcufgb/FoundryVTT-linguistic-chat/releases/latest) |

## Start here

1. [Installation](Installation): install from the manifest URL or by hand, then enable it.
2. [Speaking in a Language](Speaking-in-a-Language): the **Speaking** dropdown and who sees what.
3. [Managing Languages](Managing-Languages): which languages exist and which characters know them.
4. [Dialects](Dialects): Primordial dialects and the Pathfinder 2e elemental languages.

## More

- [How the Gibberish Is Made](How-the-Gibberish-Is-Made): sound styles and the local dictionary.
- [Settings](Settings): the module's settings.
- [Known Limitations](Known-Limitations): what this proof of concept does not do.

## For module authors

The [API](API) page covers `game.modules.get("dxcufgbs-linguistic-chat").api`, the `languagesChanged` hook and the chat message flags.

## Help

Something not working? Check [Known Limitations](Known-Limitations) first, then [open an issue](https://github.com/dxcufgb/FoundryVTT-linguistic-chat/issues).
