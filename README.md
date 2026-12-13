# Heroes Unbound - Roll Call

A character library module for Heroes Unbound, containing pre-generated heroes, villains, and NPCs.

## Installation

1. Extract this folder to your Foundry VTT `Data/modules/` directory
2. Launch Foundry VTT
3. Enable "Heroes Unbound - Roll Call" in your world's Module Settings
4. Find the "Roll Call" compendium in your Compendium sidebar

## Usage

- **View Characters:** Open the Roll Call compendium to browse available characters
- **Use in Game:** Drag characters from the compendium into your Actors directory to use them
- **Add Your Own:** Unlock the compendium (right-click > Toggle Edit Lock, or the padlock in the
  compendium header), then drag characters from your Actors directory into the Roll Call compendium
  to save them. Drag a whole Actors *folder* to import many at once.

## Requirements

- Foundry VTT v13 or v14
- Heroes Unbound! system v9.34.0 or higher

## Updating safely

Installing or updating this module replaces its folder, and with it anything
you added to the compendium inside Foundry. Before you update, export the
module folder from The Forge (Data → modules → heroes-unbound-roll-call) so
any new characters can be built into the next release.

## Version History

**2.1.0** - Foundry v14
- Ships the full Roll Call library: 106 characters in 29 folders.
- Old Rated Qualities converted to Qualities (rating kept in the name).
- Compatible with Foundry v13 and v14; installs and updates from GitHub.

**2.0.0** - v13 compatibility
- Rebuilt the compendium pack in LevelDB format (Foundry v13 retired the legacy NeDB `.db`
  format; the old flat file could display but could not accept writes on v13). Drag-and-drop
  into the compendium now works on v13.

**1.0.0** - Initial release
- Empty compendium ready for your characters!

---

Created for Heroes Unbound! by Aldo J. Regalado.
