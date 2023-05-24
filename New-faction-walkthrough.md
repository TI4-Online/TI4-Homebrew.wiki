## GitHub repository

Clone this repository (various methods).

## Node.js, Yarn

First, install [node.js](https://nodejs.org/en) and [yarn](https://classic.yarnpkg.com/lang/en/docs/install).  If you aren't comfortable with those a web search can find alternative methods to install them.

From the command line, change to the TI4-Homebrew directory and run:
* `yarn install`
* `yarn setup`
* `yarn dev` 
* (optionally `yarn watch` to keep local changes in sync with TTPG)

## Image assets

Create a directory under `TI4-Homebrew/assets/Textures/<your name>`, in this case the final name is `king-in-yellow`.

It's helpful to merge related cards into cardsheets (e.g., join the all leaders' face images into one file, and back images into another).  The image sizes aren't mandatory, these are suggestions to look good with zoom without consuming too much video memory.  JPG images are smaller than PNG, use JPG unless you need transparency.

For this faction, we create:
| File name | Image size | Notes | Preview |
|-|-|-|-|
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

Create a directory under `TI4-Homebrew/assets/Templates/<your name>`, in this case the final name is `king-in-yellow`.  Also open a text file somewhere to track the template ids for later script injection.

Open TTPG, select "Editor" then "TI4 Homebrew (Dev)" from the packages list, and "Edit selected package".

#### Faction Sheet

From the editor click "Create new object" then "Tile / Token".  Select the image "<yours>/<faction sheet back>.jpg".  (Yes, for faction sheets the face and back images are swapped; this was so you see the "face" when looking at objects in the editor before the "flip" option existed.)

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).  At the bottom, the Metadata tells the TI4 mod this is a faction sheet, fill in `sheet.faction:homebrew.<yours>/<short-name>` (in our case, `sheet.faction:homebrew.king_in_yellow/king_in_yellow`).

In the "Card Stack Properties" pane set the Front image, and Back Image Type to "Separate file" then set that to the <faction sheet face> image.  Set the size to W 28, H 19, T 0.1.  Uncheck "allow stacking".

At the bottom of the "Card" pane, copy the Metadata from the Object Properties window here too.

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your template ids file add a line: `sheet.faction:homebrew.<yours>/<short-name> : <template id>,`

#### Faction Tokens

#### Home System Tile

From the editor click "Create new object" then "Generic".  Select the model file "tiles/basic.obj".

In the "Object Properties" pane optionally change the template name (this is what players see when looking through available objects but is not used in-game).  Set the size to 10.0 x 11.55 x 0.25.  At the bottom, the Metadata tells the TI4 mod this is a system tile, fill in `tile.system:homebrew.<yours>/<#>` (in our case, `tile.system:homebrew.king_in_yellow/998`).

In the "Model" pane, change the texture to point at the system tile image.  System tiles only create one side (notice it is hollow when viewed from below), click "+" to add a second model, again using "tiles/basic.obj" and for the second model set the Texture to "ti4/reverse_homeworld_c.png", set the Rotation X to 180, and Primary Color to 91FB85.

In the "Collider" pane, click "+" and set the Model to "tiles/collider.obj".

Finally click the small clipboard icon on the right side of the "Object Properties" pane, that will copy the template id to your clipboard.  In your template ids file add a line: `tile.system:homebrew.<yours>/<#> : <template id>,`

If you later spawn the tile manually in game it may have the wrong size.  This is normal, when you unpack the faction or reset the system tiles box it will scale them correctly.
