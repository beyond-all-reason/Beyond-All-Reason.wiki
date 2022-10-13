So you have decided to check out the repository, to have a look at what is present inside of it.

You may use any other IDE (dont use notepad++, notepad++ is **not** an IDE) you wish, like Visual Studio Code, and install a Lua Language Server extension for it, but that is not covered here. 

## Installation steps:

### Download and install Zerobrane Studio, this will be referred to as ZB.

From [https://studio.zerobrane.com/](https://studio.zerobrane.com/)

### Clone the BAR repository (this one) as per the instructions in its readme.md

### Open `BAR/data/games/BAR.sdd/modinfo.lua` with ZB.

### Set the root of the ZB project to be the modinfo.lua file like so:

![image](https://user-images.githubusercontent.com/109391/195586173-e6b74f7b-c320-45d7-abeb-d645593a02e9.png)

### Validate the lua syntax of any changes you make by clicking on the Execute button [F6]

### Set menu item `Project/Lua Interpreter` to `Lua`

### Set up autocompletion of Spring API and unitDef's with: [https://github.com/beyond-all-reason/ZBStudioAPI](https://github.com/beyond-all-reason/ZBStudioAPI)
