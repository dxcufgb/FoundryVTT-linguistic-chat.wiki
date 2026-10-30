# How the gibberish is made (no external service)

No translation service knows Elvish or Dwarvish, so words are generated offline.

- Each language has its own sound style (Elvish is soft and flowing, Orc harsh, Deep Speech guttural with apostrophes, Thieves' Cant slangy, Common Sign Language shows `*gestures*`, etc.).
- Each English word is turned into a fantasy word built from that style's sounds, deterministically, so the same word is always the same in a given language.
- Every English → fantasy pair is also saved in a local dictionary (client setting `translationCache`) and reused.
- The sender generates the text once and stores it on the chat message, so all viewers see identical text.
- Primordial dialects (Aquan, Auran, Ignan, Terran) share a style but have different words. See [Dialects](Dialects).
