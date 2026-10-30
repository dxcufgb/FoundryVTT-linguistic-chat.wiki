# Installation

Requires Foundry VTT **v13**. Works with any system; D&D 5e and Pathfinder 2e get their language lists automatically.

## Option 1: Manifest URL

In Foundry: *Add-on Modules → Install Module*, paste

`https://github.com/dxcufgb/FoundryVTT-linguistic-chat/releases/latest/download/module.json`

and click **Install**.

The manifest URL always points at the newest release ([Releases](https://github.com/dxcufgb/FoundryVTT-linguistic-chat/releases)).

## Option 2: Manual install

1. Get the files: `git clone https://github.com/dxcufgb/FoundryVTT-linguistic-chat.git` (or download the repository as a ZIP and extract it).
2. Put the folder in Foundry's user data `modules` directory. **The folder must be named `dxcufgbs-linguistic-chat`** (it must match the `id` in `module.json`, so rename the cloned/extracted folder). Typical locations:
   - Windows: `%localappdata%\FoundryVTT\Data\modules\dxcufgbs-linguistic-chat`
   - macOS: `~/Library/Application Support/FoundryVTT/Data/modules/dxcufgbs-linguistic-chat`
   - Linux: `~/.local/share/FoundryVTT/Data/modules/dxcufgbs-linguistic-chat`
   - Hosted/Docker setups: the `Data/modules` folder inside your data volume.

   (Check *Configuration → User Data Path* in Foundry's setup screen if unsure.)
3. Restart Foundry (or return to the setup screen and refresh) so the module is detected.

## Enabling it

1. Launch your world as GM, open *Game Settings → Manage Modules*, tick **Dxcufgb's Linguistic Chat**, and save. The world reloads.
2. Open *Game Settings → Configure Settings → Dxcufgb's Linguistic Chat → Manage Languages* to review the languages, preview how each sounds, and assign languages to characters (dnd5e/pf2e language traits are picked up automatically). See [Managing Languages](Managing-Languages).
3. Players will see a **Speaking** dropdown above the chat box listing the languages their character knows. See [Speaking in a Language](Speaking-in-a-Language).
