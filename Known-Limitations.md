# Known PoC limitations

- The original text is kept in the message content (needed so knowers see plain text), so a technically savvy player could read it from the message data. Not secure against cheating.
- Inline rolls / enrichers are not processed in translated messages; `/commands` are never translated.
- Already-rendered messages don't refresh when you change controlled token; reload the chat to update.
- Tested in a live game with dnd5e 5.2.5. Other systems (e.g. Pathfinder) are not tested yet.

Something else wrong? [Open an issue](https://github.com/dxcufgb/FoundryVTT-linguistic-chat/issues).
