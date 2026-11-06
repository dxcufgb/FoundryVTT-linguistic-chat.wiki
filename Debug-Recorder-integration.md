# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. If Dxcufgb's Debug Recorder is installed, Linguistic Chat adds its state and decisions to the recording; without it nothing changes. It never records message text, words, translations, speaker or actor names, or language labels. Language ids the GM added, or typed into a character sheet, are recorded as `custom`.

**Snapshot**

- `gameSystem`, `languageSource` (`system` / `fallback`)
- `dialects`: the result, and for each parent language `added` / `alreadyPresent` / `noParent`
- `languages`: the counts `total`, `universal`, `fromSystem`, `gmOverrides`, `gmAdded`
- `user`: `isGM`, the number of actors, the number of controlled tokens, known language ids, `selectedLanguageKnown`
- `dictionary`: the number of languages and words, `savePending`
- `bars`: total and shown
- `messagesWithLanguage`
- `counters`: `sent`, `sendFailed`, `understood`, `notUnderstood`
- `lastError`

**Breadcrumbs**

- `send.translate`: language, style, word count
- `send.skip`: language, and the reason `empty` / `command` / `notKnown`
- `send.error`: language, `outcome: sendFailed`
- `render.decide`: language, the outcome `understood` / `notUnderstood`, and the reason `gmSeesAll` / `author` / `knows` / `unknownLanguage`
- `render.skip`: the reason `noContent`
- `bar.select`: the language, or `plain` for Common
- `bar.inject`: inputs, added, removed
- `manager.open`, `manager.save`, `manager.cancel`: counts only
- `dialects.add`: the result
- `dictionary.save`: language and word counts
