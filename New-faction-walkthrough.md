This document walks through adding a new homebrew faction.  It includes:
1. setting up the development environment (github, node, yarn).
1. creating the image assets.
1. creating the TTPG object templates.
1. injecting the faction into the TI4 mod.

## GitHub repository

Clone this repository (various methods).

## Node.js, Yarn

This step is optional, if you don't use these you can manually copy files into the TTPG directory (be careful it a mod update can clobber your changes so keep a backup elsewhere!).

Install [node.js](https://nodejs.org/en) and [yarn](https://classic.yarnpkg.com/lang/en/docs/install).  If you aren't comfortable with those a web search can find alternative methods to install them.

From the command line, change to the TI4-Homebrew directory and run:
* `yarn install`
* `yarn setup`
* `yarn refresh`
* `yarn dev` 
* (optionally `yarn watch` to keep local changes in sync with TTPG)

## Image assets

Create a directory under `TI4-Homebrew/assets/Textures/<your name>`, in this case the final name is `king-in-yellow`.

It's helpful to merge related cards into cardsheets (e.g., join the all leaders' face images into one file, and back images into another).  The image sizes aren't mandatory, these are suggestions to look good with zoom without consuming too much video memory.  JPG images are smaller than PNG, use JPG unless you need transparency.

For this faction, we create:
| File name | Image size | Notes | Preview |
|-|-|-|-|
| kiy-faction-icon.jpg | 256x256 | JPG without transparency | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-icon.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-icon.jpg) |
| kiy-faction-icon.png | 256x256 | PNG with transparency | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-icon.png" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-icon.png) |
| kiy-faction-sheet-back | 2048x1380 ||[<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-sheet-back.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-sheet-back.jpg) |
| kiy-faction-sheet-face | 2048x1380 || [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-sheet-face.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-sheet-face.jpg) |
| kiy-faction-tokens.jpg | 512x512 || [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-tokens.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-faction-tokens.jpg) |
| kiy-home-system-tile.jpg | 1024x1024 || [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-home-system-tile.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-home-system-tile.jpg) |
| kiy-leaders-back.jpg | 1500x1000 | Each card is 750x500 | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-leaders-back.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-leaders-back.jpg) |
| kiy-leaders-face.jpg | 1500x1000 | Each card is 750x500 | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-leaders-face.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-leaders-face.jpg) |
| kiy-planets-back.jpg | 500x750 | Each card is 500x750 | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-planets-back.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-planets-back.jpg) |
| kiy-planets-face.jpg | 500x750 | Each card is 500x750 | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-planets-face.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-planets-face.jpg) |
| kiy-promissory-face.jpg | 500x750 || [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-promissory-face.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-promissory-face.jpg) |
| kiy-tech-green-face.jpg | 1500x500 | Each card is 750x500 | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-tech-green-face.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-tech-green-face.jpg) |
| kiy-token.jpg | 256x256 | Custom component | [<img src="https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-token.jpg" height="100">](https://raw.githubusercontent.com/TI4-Online/TI4-Homebrew/main/assets/Textures/king-in-yellow/kiy-token.jpg) |

## TTPG Objects

All factions are referenced by a "short name", used internally by the TI4 mod to link various faction components to the faction.  This short name is not displayed during play.  For this example we'll use `king-in-yellow` as the short name, meaning things like the faction sheet, command token, control token, etc must use the **exact** same name to link correctly.

Create a directory under `TI4-Homebrew/assets/Templates/<your name>` where you will create object templates, in this case the final name is `king-in-yellow`.

Open TTPG, select "Editor" then "TI4 Homebrew (Dev)" from the packages list, and "Edit selected package".

![Screenshot 2023-05-24 at 10 34 16 AM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/d3a20687-e7a9-4457-a5fd-db0d26e38fed)

For this demo faction, we'll be creating the following object templates:

![Screenshot 2023-05-25 at 11 49 46 AM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/8ca771e6-680c-4489-b6a9-67166595bdf1)

#### Injection Token

![Screenshot 2023-05-25 at 10 50 32 AM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/1be4801a-5036-4dbf-ac51-525761a8325f)

First, let's create an object players to spawn in game to register/inject the homebrew faction with the TI4 mod.  Regrettably we don't have a standardized way of doing this so some homebrew does it differently.  These instructions lay out a (hopefully) intuitive way for players to load your content.

First create a file in `TI4-Homebrew/src/<your name>/inject.js`, in this case the final name is `TI4-Homebrew/src/king-in-yellow/inject.js`.  Copy the following into your inject.js script:

`const nsidToTemplateId = {}`

From the editor click "Create new object" then "Generic".  For the model use "ti4/tokens/round-msh.obj".

In the "Object Properties" set the template name to "LOAD <name>", I'm using ".LOAD KING IN YELLOW" (I decided to prefix the name with a dot so this object gets listed first).  Uncheck "snap object".  Set the script to your inject.js file (if the file isn't there, run "yarn refresh" to make sure your dev setup is mirrored to the TTPG mod location).

In the "Model" pane, set the Texture to your faction icon JPG file (make sure to use the opaque JPG and not the transparent PNG).

In the collision pane click "+" and select "ti4/round-col.obj" as the model.

#### Faction Sheet

![Screenshot 2023-05-24 at 5 54 49 PM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/119bc580-c6a2-45ca-85cf-c1d55ee723e6)

From the editor click "Create new object" then "Tile / Token".  Select the image "<yours>/<faction sheet back>.jpg".  (Yes, for faction sheets the face and back images are swapped; this was so you see the "face" when looking at objects in the editor before the "flip" option existed.)

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).  At the bottom, the Metadata tells the TI4 mod this is a faction sheet, fill in `sheet.faction:homebrew.<yours>/<short-name>` (in our case, `sheet.faction:homebrew.king_in_yellow/king_in_yellow`).

In the "Card Stack Properties" pane set the Front image, and Back Image Type to "Separate file" then set that to the <faction sheet face> image.  Set the size to W 28, H 19, T 0.1.  Uncheck "allow stacking".

At the bottom of the "Card" pane, copy the Metadata from the Object Properties window here too.

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `sheet.faction:homebrew.<yours>/<short-name> : <template id>,` between the `nsidToTemplateId` curly braces.

#### Faction Tokens

![Screenshot 2023-05-24 at 6 04 06 PM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/5d3a5fe6-8125-4b13-a56e-e47b3f590fb9)

From the editor click "Create new object" then "Generic".  Select the model file "tokens/player-command.obj".

In the "Object Properties" pane, optionally change the template name, uncheck "snap object" then scroll to the bottom and set the metadata to `token.command:homebrew.{x}/{short-name}` (in our case, `token.command:homebrew.king_in_yellow/king_in_yellow`.

In the "Model" pane, set the Texture to the token image (containing both command and control token images), and the "Mask Map" to "ti4/faction_x.png" (this makes it so color tint only affects the border).

In the "Collision" pane click "+" and give it the same "tokens/player-command" model for the collider.

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `"token.control:homebrew.<yours>/<short-name>" : "<template id>",` between the `nsidToTemplateId` curly braces.

Repeat this process for "tokens/player-owner.obj" (should be player-control.obj, but for historic reasons this uses the old name).  Set the metadata (and line in inject.js) to `token.control:homebrew.{x}/{short-name}`

#### Home System Tile

![Screenshot 2023-05-24 at 10 35 16 AM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/4a60736d-fa85-401a-8566-fbe31a338b90)

From the editor click "Create new object" then "Generic".  Select the model file "tiles/basic.obj".

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).  Set the size to 10.0 x 11.55 x 0.25.  At the bottom, the Metadata tells the TI4 mod this is a system tile, fill in `tile.system:homebrew.<yours>/<#>` (in our case, `tile.system:homebrew.king_in_yellow/998`).  **The <#> must be a number**, in retrospect a generic string with letters would have been easier for homebrew but all the legacy map string tools expect numbers.

In the "Model" pane, change the texture to point at the system tile image.  System tiles only create one side (notice it is hollow when viewed from below), click "+" to add a second model, again using "tiles/basic.obj" and for the second model set the Texture to "ti4/reverse_homeworld_c.png", set the Rotation X to 180, and Primary Color to 91FB85.

In the "Collider" pane, click "+" and set the Model to "tiles/collider.obj".

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `"tile.system:homebrew.<yours>/<#>" : "<template id>",` between the `nsidToTemplateId` curly braces.

If you later spawn the system tile manually in game it may have the wrong size.  This is normal, when you unpack the faction or reset the system tiles box it will scale them correctly.

#### Leader Deck

![Screenshot 2023-05-25 at 9 54 08 AM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/1dffecd5-0632-4a5d-8c6c-d3b1eba07984)

From the editor click "Create new object" then "Card".  Select your leaders-face.jpg image file.

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).

In the "Card Stack Properties" pane, change the "back image type" to "separate file indexed like front" and the image to leaders-back.jpg.  Change the "Card in Image" value to the number of rows and columns in the cardsheet.  Change the size to 6.3 x 4.2 x 0.05.  Set the "Hidden Type" to "Card Back" (this is how they appear when in a card holder).

Now we set up the individual cards.  Where you see "Card 1/1" click the "++" to create an entry for each card (or "+" multiple times to create one card at a time).  If the cardsheet has blanks you can later remove them by navigating to the blank card and clicking "-".

One card at a time (using the "<" and ">" to move between cards), fill in the name to match the card, and in the metadata one of:
1. `card.leader.agent.{short-name}:homebrew.{x}/{card-name}`
1. `card.leader.commander.{short-name}:homebrew.{x}/{card-name}`
1. `card.leader.hero.{short-name}:homebrew.{x}/{card-name}`
1. `card.leader.mech.{short-name}:homebrew.{x}/{card-name}`

Our agent is `card.leader.agent.king_in_yellow:homebrew.king_in_yellow/repairer_of_reputations`.  Notice the card name is "script friendly", this internal name is used to associate any unit modifiers or scripted special abilities.  It also allows the in-game card name to change (e.g. for another language) while using the metadata name for scripting.

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `"card.leader:homebrew.<x>/0" : "<template id>",` between the `nsidToTemplateId` curly braces (this registers the whole deck, we name it "0" in case the deck is too large and needs to be split into 0, 1, 2, etc).

#### Planets

From the editor click "Create new object" then "Card".  Select your planets-face.jpg image file.

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).

In the "Card Stack Properties" pane, change the "back image type" to "separate file indexed like front" and the image to planets-back.jpg.  Change the "Card in Image" value to the number of rows and columns in the cardsheet.  Change the size to 4.2 x 6.3 x 0.05.  Set the "Hidden Type" to "Card Back" (this is how they appear when in a card holder).

Now we set up the individual cards.  Where you see "Card 1/1" click the "++" to create an entry for each card (or "+" multiple times to create one card at a time).  If the cardsheet has blanks you can later remove them by navigating to the blank card and clicking "-".

One card at a time (using the "<" and ">" to move between cards), fill in the name to match the card, and in the metadata `card.planet:homebrew.{x}/{card-name}` (in our case, `card.planet:homebrew.king_in_yellow/carcosa`).  It's important the planet name in the metadata matches your system information (see script injection).

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `"card.planet:homebrew.<x>/0" : "<template id>",` between the `nsidToTemplateId` curly braces (this registers the whole deck, we name it "0" in case the deck is too large and needs to be split into 0, 1, 2, etc).

#### Promissory Card

From the editor click "Create new object" then "Card".  Select your promissory-face.jpg image file.

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).

In the "Card Stack Properties" pane, change the "back image type" to "separate file" and the image to "ti4/promissory.back.jpg" (use this image for all cards, from the shared "ti4" set).  Change the "Card in Image" value to the number of rows and columns in the cardsheet.  Change the size to 4.2 x 6.3 x 0.05.  Set the "Hidden Type" to "Card Back" (this is how they appear when in a card holder).

Now we set up the individual cards.  Where you see "Card 1/1" click the "++" to create an entry for each card (or "+" multiple times to create one card at a time).  If the cardsheet has blanks you can later remove them by navigating to the blank card and clicking "-".

One card at a time (using the "<" and ">" to move between cards), fill in the name to match the card, and in the metadata `card.promissory.{short-name}:homebrew.{x}/{card-name}` (in our case, `card.promissory.king_in_yellow:homebrew.king_in_yellow/unspeakable_oath`).

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `"card.promissory:homebrew.<x>/0" : "<template id>",` between the `nsidToTemplateId` curly braces (this registers the whole deck, we name it "0" in case the deck is too large and needs to be split into 0, 1, 2, etc).

#### Tech Deck

From the editor click "Create new object" then "Card".  Select your tech-green-face.jpg image file.  (You can place all tech into a single deck with a generic back, or separate decks if you want the back to have the correct color/symbol.  These instructions show per-color.)

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).

In the "Card Stack Properties" pane, change the "back image type" to "separate file" and the image to "ti4/technology/green.back.jpg" (use this image for all cards, from the shared "ti4" set).  Change the "Card in Image" value to the number of rows and columns in the cardsheet.  Change the size to 6.3 x 4.2 x 0.05.  Set the "Hidden Type" to "Card Back" (this is how they appear when in a card holder).

Now we set up the individual cards.  Where you see "Card 1/1" click the "++" to create an entry for each card (or "+" multiple times to create one card at a time).  If the cardsheet has blanks you can later remove them by navigating to the blank card and clicking "-".

One card at a time (using the "<" and ">" to move between cards), fill in the name to match the card, and in the metadata `card.technology.green.{short-name}:homebrew.{x}/{name}` (in our case, `card.technology.green.king_in_yellow:homebrew.king_in_yellow/leroy_engine` for the first of two cards).

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your inject.js add a line: `"card.technology:homebrew.<x>/0" : "<template id>",` between the `nsidToTemplateId` curly braces (this registers the whole deck, we name it "0" in case the deck is too large and needs to be split into 0, 1, 2, etc).

#### Custom Component

This faction has a custom token.  Instructions for custom content most likely mirror one of the sections above.

## Faction Injection (Scripting)

Now that all the components exist, we need to tell the TI4 mod about them so it can unpack the faction, detect the home system, apply unit attributes, etc.

We'll go through it, but see the final [inject.js](https://github.com/TI4-Online/TI4-Homebrew/blob/main/src/king-in-yellow/inject.js) for the whole picture.

#### Template IDs

Our inject.js should have all the template ids, in our case:
```
const nsidToTemplateId = {
  "sheet.faction:homebrew.king_in_yellow/king_in_yellow": "8E8BF90DB842C61F143D3BBC14B742F0",
  "token.command:homebrew.king_in_yellow/king_in_yellow": "7A5A15846E46FAD957FBD994BDD9411B",
  "token.control:homebrew.king_in_yellow/king_in_yellow": "0C5B538C3E4B2BD163AE18998122FCC2",
  "tile.system:homebrew.king_in_yellow/998": "D7686B45E5440ED86B92F6B4F65BB844",
  "card.leader:homebrew.king_in_yellow/0": "74973EEE98495943F84800BD41EA9F2F",
  "card.planet:homebrew.king_in_yellow/0": "3AC074FE1845CD09A1D7D1A8D47623CB",
  "card.promissory:homebrew.king_in_yellow/0": "49741CA1344FB9FBA48ECBBCC09B0395",
  "card.technology:homebrew.king_in_yellow/0": "888951E1834B33571ECED1AE9DEEDEBD",
  "token:homebrew.king_in_yellow/king_in_yellow": "E658619C3F4D9CBD0C5D41BDE57AE2A9",
};
```

Now to add more details.  First, add the following to the top of the file:

`const { world, refPackageId } = require("@tabletop-playground/api");`

#### English names

Next add a new block with the English names of various things (a different set could be registered for a different language):

```
const localeStrings = {
  "faction.abbr.king_in_yellow": "King In Yellow",
  "faction.full.king_in_yellow": "The King In Yellow",
  "planet.carcosa": "Carcosa",
  "technology.name.leroy_engine": "Leroy Engine",
  "technology.name.entropic_escapement": "Entropic Escapement",
  "unit.flagship.monument_to_the_king": "Monument to the King",
  "unit.mech.byakhee_monolith": "Byakhee Monolith",
};
```

#### Faction

Now the faction information:

```
const factions = [
  {
    faction: "king_in_yellow",
    abilities: [
      "song_that_the_hyades_shall_sing",
      "where_flap_the_tatters_of_the_king",
      "must_die_unheard_in_lost_carcosa",
    ],
    commodities: 4,
    home: 998,
    icon: "king-in-yellow/kiy-faction-icon.png",
    leaders: {
      agents: ["repairer_of_reputations"],
      commanders: ["the_lake_of_hali"],
      heroes: ["act_iii"],
    },
    packageId: refPackageId,
    promissoryNotes: ["unspeakable_oath"],
    source: "homebrew.king_in_yellow",
    startingTech: ["self_assembly_routines", "psychoarchaeology"],
    startingUnits: {
      carrier: 1,
      destroyer: 1,
      dreadnought: 1,
      fighter: 2,
      infantry: 3,
      space_dock: 1,
    },
    techs: ["leroy_engine", "entropic_escapement"],
    units: ["monument_to_the_king", "byakhee_monolith"],
    unpackExtra: [
      {
        tokenNsid: "token:homebrew.king_in_yellow/king_in_yellow",
      },
    ],
  },
];
```

It's important that the spellings match the metadata in the various components' object templates.  The icon is the path to the transparent PNG file (note the hyphens instead of underscores, as a convention we use hyphens in directory and file names, but underscores in internal ids).

See [faction.data.js](https://github.com/TI4-Online/TI4-TTPG/blob/main/src/lib/faction/faction.data.js) for the TI4 factions.

#### System tiles, planet cards

```
const systems = [
  {
    tile: 998,
    source: "homebrew.king_in_yellow",
    home: true,
    packageId: refPackageId,
    img: "king-in-yellow/kiy-home-system-tile.jpg",
    planets: [{ localeName: "planet.carcosa", resources: 2, influence: 4 }],
  },
];
```

In this case we only add one system, the `[]` list could have multiple entries.

See [system.data.js](https://github.com/TI4-Online/TI4-TTPG/blob/main/src/lib/system/system.data.js) for the TI4 mod systems with many examples of additional system and planet attributes.

#### Technologies

For the technology strategy card to show faction technologies we need to tell the mod about them.

```
const technologies = [
  {
    localeName: "technology.name.leroy_engine",
    cardNsid:
      "card.technology.green.king_in_yellow:homebrew.king_in_yellow/leroy_engine",
    type: "Green",
    requirements: { Green: 1 },
    source: "homebrew.king_in_yellow",
    faction: "king_in_yellow",
  },
  {
    localeName: "technology.name.entropic_escapement",
    cardNsid:
      "card.technology.green.king_in_yellow:homebrew.king_in_yellow/entropic_escapement",
    type: "Green",
    requirements: { Green: 2 },
    source: "homebrew.king_in_yellow",
    faction: "king_in_yellow",
  },
];
```

See [technology.data.js](https://github.com/TI4-Online/TI4-TTPG/blob/main/src/lib/technology/technology.data.js) for the TI4 technologies.

#### Units

We need to inject flagship and mech, plus any other custom faction units.  Unit attributes only need to specify if different from the default values.

```
const unitAttrs = [
  {
    unit: "flagship",
    upgradeLevel: 1,
    localeName: "unit.flagship.monument_to_the_king",
    move: 0,
    capacity: 0,
  },
  {
    unit: "mech",
    upgradeLevel: 1,
    localeName: "unit.mech.byakhee_monolith",
    triggerNsid:
      "card.leader.mech.king_in_yellow/homebrew.king_in_yellow/byakhee_monolith",
    antiFighterBarrage: { dice: 2, hit: 6 },
    spaceCombat: { dice: 1, hit: 6 },
  },
];
```

See [unit-attrs.data.js](https://github.com/TI4-Online/TI4-TTPG/blob/main/src/lib/unit/unit-attrs.data.js) for the TI4 units.

#### Unit modifiers.

This faction does not have any special unit modifiers, we'll give it an empty list:

```
const unitModifiers = []
```

#### Inject the faction

After filling out all the faction data we're ready to tell the TI4 mod about the faction:

```
world.TI4.homebrew.inject({
  localeStrings,
  factions,
  nsidToTemplateId,
  systems,
  technologies,
  unitAttrs,
  unitModifiers,
});
```

Finally add a line to confirm the script ran:

```
console.log("loaded king_in_yellow");
```

Now you're done!  Re-run "yarn refresh" to make sure the script is copied in to the TTPG module, and now when you spawn the "_LOAD" token it will register the faction and components.  (See the main [README](https://github.com/TI4-Online/TI4-Homebrew) for instructions on loading the TI4-Homebrew content on top of the TI4-TTPG module.)

![Screenshot 2023-05-25 at 1 00 58 PM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/c5357686-113b-4045-8efd-22bcc3e4453b)

![Screenshot 2023-05-25 at 1 20 16 PM](https://github.com/TI4-Online/TI4-Homebrew/assets/385509/8c178a52-d78a-4e65-bdf8-073ee3f1bd9c)

## Troubleshooting

I strongly recommend using a code editor (I use VSCode) that can point out JavaScript syntax errors.

Inside TTPG turn on the script console to see any errors: settings > game > (scroll down) advanced interface settings > enable "Scripting UI in Game".  This will add a new tab to your chat window with script messages.