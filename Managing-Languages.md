# Managing languages

Configure via *Module Settings → Dxcufgb's Linguistic Chat → Manage Languages* (GM): define languages (`id | Label | sound style | universal`) and list language ids per character.

## Where the language list comes from

**The language list comes from the active game system**:

| System | Language list |
| --- | --- |
| D&D 5e | `CONFIG.DND5E.languages` |
| Pathfinder 2e | `CONFIG.PF2E.languages` |
| Other systems that define it | `CONFIG.<SYSTEM>.languages` |

Systems that define none fall back to the built-in D&D 5e/5.5e list.

Character languages are read from the system's own traits (dnd5e `traits.languages`, pf2e `details.languages`, including custom entries) in addition to the module's per-character list.

## Sound styles

Each language is mapped to a sound style; known ids have a fixed one, others get one assigned deterministically. The styles you can type in a definition: `elvish`, `dwarvish`, `giant`, `gnomish`, `goblin`, `halfling`, `orc`, `abyssal`, `celestial`, `deep`, `draconic`, `infernal`, `primordial`, `sylvan`, `undercommon`, `druidic`, `cant`, `sign`. Mark a language `universal` (or `u`, `true`, `*`) to make everyone know it, like Common. See [How the Gibberish Is Made](How-the-Gibberish-Is-Made).

## Changing the list

The GM can override styles, labels or add extra languages in *Manage Languages* (only differences from the system list are stored).

## Preview

The dialog includes a live **preview**: pick a language, type some text, and see how it will sound (nothing is saved to the dictionary by previewing).

## Dialects

Primordial dialects and the Pathfinder 2e elemental languages have their own rules: see [Dialects](Dialects).
