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

