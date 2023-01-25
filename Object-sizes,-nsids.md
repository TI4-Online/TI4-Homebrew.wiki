1. Object type.
2. Suggested image dimensions (pixels).
3. Game object size (cm).
4. NSID (fill in {} values, `name` is object name, `faction` is faction's NSID name).

Prefer JPG image format over PNG for smaller file sizes.

For anything with a "card" type (decks, even single cards): make sure to set the game object size for individual cards and not the deck (top right, "card stack properties"), as well as set NSIDs for individual cards instead of the deck itself.

Learn more about NSIDs on the [NSID wiki page](https://github.com/TI4-Online/TI4-TTPG/wiki/NSID-Namespace).

|Type|Image Suggested|Game Object Size|NSID|
|-|-|-|-|
|Faction reference card|639 x 463|8.8x 6.3 x 0.05|`card.faction_reference:homebrew.{x}/{faction}`|
|Faction sheet|2048 x 1380|19 x 28 x 0.1|`sheet.faction:homebrew.{x}/{faction}`|
|Faction token (custom format)|512 x 512|Custom object|`token.command:homebrew.{x}/{faction}`|
||||`token.control:homebrew.{x}/{faction}`|
|System tile|1024 x 1024|Custom object|`tile.system:homebrew.{x}/{#}`|
|Card|500 x 750|4.2 x 6.3 x 0.05|`card.action:homebrew.{x}/{name}`|
||||`card.agenda:homebrew.{x}/{name}`|
||||`card.alliance:homebrew.{x}/{faction}`|
||||`card.exploration.cultural:homebrew.{x}/{name}`|
||||`card.exploration.hazardous:homebrew.{x}/{name}`|
||||`card.exploration.frontier:homebrew.{x}/{name}`|
||||`card.exploration.industrial:homebrew.{x}/{name}`|
||||`card.leader.agent.{faction}:homebrew.{x}/{name}`|
||||`card.leader.commander.{faction}:homebrew.{x}/{name}`|
||||`card.leader.hero.{faction}:homebrew.{x}/{name}`|
||||`card.leader.mech.{faction}:homebrew.{x}/{name}`|
||||`card.legendary_planet:homebrew.{x}/{name}`|
||||`card.planet:homebrew.{x}/{name}`|
||||`card.promissory.{faction}:homebrew.{x}/{name}`|
||||`card.objective.public_1:homebrew.{x}/{name}`|
||||`card.objective.public_2:homebrew.{x}/{name}`|
||||`card.objective.secret:homebrew.{x}/{name}`|
||||`card.relic:homebrew.{x}/{name}`|
||||`card.technology.blue.{faction}:homebrew.{x}/{name}`|
||||`card.technology.green.{faction}:homebrew.{x}/{name}`|
||||`card.technology.red.{faction}:homebrew.{x}/{name}`|
||||`card.technology.yellow.{faction}:homebrew.{x}/{name}`|
||||`card.technology.unit_upgrade.{faction}:homebrew.{x}/{name}`|