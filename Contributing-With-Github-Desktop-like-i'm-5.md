# Introduction

This guide aims to explain the two core parts of contributing to the bar game as simply and in a step by step method as possible.<br>
It is split into two parts, **the inital setup that you should only ever need to do once**, and the repeatable contribution loop.<br>
<sub>*and Useful Tools.</sub>

## TABLE OF CONTENTS
### [1. Setting Up w/ Github Desktop](<https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#setup-w-github-desktop>)
### [2. Useful Tools](<https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#useful-tools-and-links>)
### [3. Contribution Loop](<https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#contribution-loop>)

<br><br><br>

***

# Setup w/ GITHUB DESKTOP

You will need a **github** account, make sure you are signed in, and if you don't have one create one now.<br>

## 1. Creating a Fork

You will now create your own online copy of the game, to do so, press this link:<br>
https://github.com/beyond-all-reason/Beyond-All-Reason/fork
<br><br>
This copy you are allowed to edit, and it is from it that you will make requests to add back to the core game reposatory (copy of game files).<br>
It is reffered to as a FORK, it is a copy that is aware of the orginal files that it is copied from, and as such:

- It can be easily updated to recive the same changes as its parent.
- It can easily make **`Pull Requests`**, **PR**s for short, to update its parent copy with your changes and additions.

More on how to do this and how to use this fork later.<br>
<br>

## 2. Download Github Desktop

Next you will need to download and install Github Desktop, you can do so here:<br>
https://desktop.github.com/download/
<br><br>
This is a client UI that will make using Git a lot easier, as git itself offers a lot, and is command line based.<br>
Git is used to save your changes in versioned increments so that you can return to them later if things don't work out.<br>
As well as to backup your work online, and more easily colabarate on the same mutli file project with other.

## 3. Preparring your local files

Now you will make a local copy of your online fork, so that your game can read it, and so that Github Desktop can see the changes you make.<br>
<Br>
Open Your File Browser, and navigate to your game's folder.<br>
<sub>(you can do so via the game launcher if you don't know where you saved it)</sub><br>
Then go to the `data` folder <sub>(the launcher's landing point)</sub>, and then create two things:<br>

- A textfile named `devmode`, or `devmode.txt` if you can see file extensions
- A folder named `games`

In the `games` folder create another folder named `BAR.sdd`, note the `sdd`, not to be missread as `ssd`.<br>

In Github Desktop Press the **`Current reposatory`** Button, then **`Add`**, and **`clone`**.<br>
In the Clone menu: select your Fork of the Beyond All Reason Reposatory, and set your path to your **`BAR.sdd`** folder.<br>
- **Make sure to remove any trailing '`\Beyond-All-Reason`'** from the file path.
<img src="https://github.com/user-attachments/assets/afb8e38d-7133-4aad-9578-75b79e25d3be" height="380">
<img src="https://github.com/user-attachments/assets/ab37cbfb-2bef-4aa1-942f-a35ef8974b5d" height="380"><br>
<br>
If you accidentally didn't remove the trailing `Beyond-All-Reason` folder, rename it to `BAR.sdd`,<br>
then drag it out into the games folder, as to not accidentally miss any hidden files such as the "`.git`" folder.<br>
Lastly, when Github Desktop complaints point it to the only `BAR.sdd` folder.<br>
<br>
You will need to set your singleplayer to Dev mode in the developer settings in game. (next step)

## 4. In Game Dev Mode

Launch the game as normal, leave the launcher config as normal, set to `Alpha`.<br>
You will now see a new tab in the Settings panel, Open this `Developer` Settings Tab.<br>
Near the bottom set `Singleplayer` to `Beyond All Reason Dev`.<br>
<br>
If you go into singleplayer now, it will show the version as **`BAR $VERSION`** instead of the normal number of commits dash commit hash.<br>
If the **update** is shown as missing, it means your file structure is wrong somewhere.<br>
<br>
Launch the game, press enter, and type `/widgetselector` to add a widget selector to your **`F11`** key. Search for `Auto Cheat` and enable it.<br>
Now enjoy your local dev enviroment.<br>

<br><br><br>

***

# Useful Tools and links

## [[Visual Studio Code]](https://code.visualstudio.com/download)

The game side code, not engine, is writen primarly in **LUA** and **OpenGL**.<br>
VSCode can support markdown (colored highlighting) for both of these via extensions.<br>
These extensions can be downloaded and installed using the build in market for free, we recommend:

- Lua, BY sumneko, Lua Language Server coded by Lua

To best use this Editor:<br>
`-   `right click on your BAR.sdd folder, and press the new option: **`Open with Code`**.<br>
`-or-`In Github Desktop go to **`Repository`** in the top bar, and **`Open in Visual Studio Code`**.<br>

<br><br><br>

***

# Contribution Loop

## Basic loop

**Branches.**<sub>One per fix/idea/addition</sub><br>
Each fix, idea, or addition should be on a New, appropriately named, Seperate Branch.<br>
Branches has a button in the middle of the Top Bar of Github Desktop.
<br>
**Commits.**<br>
To commit is to save your saves as a checkpoint that you can go back to.<br>
This can be done via the commit button in the bottom left of Github Desktop,<br>commiting any checked files, individual lines can be selected/unselected in the file preview.<br>
You should make a commit for every small milestone or checkpoint state that you thing you may wish to go back to in the future.
Or for every set of changes you think you may wish to undo. These commits should typically leave the code functional<br>
<br>
**Push.**<br>
To Push it to put your local work on the online version of your repo.<br>
The Push Button will be in the Top Bar to the right of the Branches Button.<br>
You should Push when a feature is complete, or when you wish for someone to view your current progress, or when you are uncomfortable with keeping something only on your local machine, e.g. something that you might work on over several days.<br>
But you may also push as often as you commit. It is up to you.
<br>
**Squshing.**<br>
Squshing turns several commits into one. This helps you maintain a clean commit history by compressing many small milestones into noteworthy feats, or by helping you hide last minute ammends that you needed to make to commit.
To squish: switch the right panel to History, and select two or more commits and rightclick.<br>
Shift + Click: selects all between A and B, CTRL + Click: adds/removes click to selection.
<br>
**Pull Request.**<br>
A pull request is requesting for a set of work to be moved from one brach to another.<br>
We typically make pull requests from our fork's branches to BAR (orgin's) master branches, to have them be added to the game.<br>
A pending pr will one day (hopefully) get reviewed, and feedback provided, or if adequate and functional merged and added to the game. After this it will most likely be safe to delete the branch.


### Branches

Your reposatory has something called Branches, you should make a branch for every individual idea, addition, or fix.<br>
You don't want to be working on your master branch, sometimes called main. This is as instead each branch will be something you might delete if it is no longer need after it is merged into the game.<br>
<br>
To create a Branch, press the **`Current Branch`** button,<br>
it will have the name of the current branch under it so might say "current branch master"<br>
<br>
Then press **`New Branch`**, and give it a name that vagely describes the feature, idea, or fix, or don't.

### Commits


todo: due time constraints.
mention to make new branches to work on, commiting, squshing commits, pushing, updating from master and making a pull request.


