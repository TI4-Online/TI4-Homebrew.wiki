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
| File name | Image size | Notes |
|-|-|-|
| kiy-faction-icon.png | 256x256 | PNG with transparency |
| kiy-faction-sheet-back | 2048x1380 ||
| kiy-faction-sheet-face | 2048x1380 ||
| kiy-faction-tokens.jpg | 512x512 ||
| kiy-home-system-tile.jpg | 1024x1024 ||
| kiy-leaders-back.jpg | | Each card is 750x500, combined image size varies |
| kiy-leaders-face.jpg | | Each card is 750x500, combined image size varies |
| kiy-planets-back.jpg | | Each card is 500x750, combined image size varies |
| kiy-planets-face.jpg | | Each card is 500x750, combined image size varies |
| kiy-promissory-face.jpg | 500x750 ||
| kiy-tech-green-back.jpg |  | Each card is 500x750, combined image size varies (generic version available) |
| kiy-tech-green-face.jpg |  | Each card is 500x750, combined image size varies |
| kiy-token.jpg | 256x256 | (this is a non-standard component) |