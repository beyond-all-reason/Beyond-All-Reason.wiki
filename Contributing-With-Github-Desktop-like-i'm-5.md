# Introduction

This guide aims to explain the two core parts of contributing to the bar game as simply and in a step by step method as possible.<br>
It is split into two parts, **the inital setup that you should only ever need to do once**, and the repeatable contribution loop.

***

# Setup w/ GITHUB DESKTOP

You will need a **github** account, make sure you are signed in, and if you don't have one create one now.<br>

## 1. Creating a Fork

You will now create your own online copy of the game, to do some press this link:<br>
https://github.com/beyond-all-reason/Beyond-All-Reason/fork
<br><br>
This copy you are allowed to edit, and it is from it that you will make requests to add back to the core game reposatory.<br>
It is reffered to as a FORK, it is a copy that refrences the orginal game, and as such can easily be updated or request to update its parent.<br>
More on how to do this and how to use this fork later.<br>
<br>

## 2. Download Github Desktop

Next you will need to download and install Github Desktop, you can do so here:<br>
https://desktop.github.com/download/
<br><br>
This is a client UI that will make using Git a lot easier, as git itself offers a lot, and is command line based.<br>
Git is used to save your changes in versioned increments so that you can return to them later.<br>
As well as to backup your work online, and more easily colabarate on the same mutli file project with other.

## 3. Preparring your local files

Now you will make a local copy of your online fork, so that your game can read it, and so that Github Desktop can acknowledge the changes you make.<br>
<Br>
Open Your File Browser, and navigate to your game's folder (you can do so via the game launcher if you don't know where you saved it)<br>
Then go to the `data` folder (via launcher landing point), and then create two things:<br>

- A textfile named `devmode`, or `devmode.txt` if you can see file extensions
- A folder named `games`

In the `games` folder create another folder named `BAR.sdd`, note the `sdd`, not to be missread as `ssd`.<br>
Keep the file browser open, and Navigate back to Github Desktop.<br>

In Github Desktop Press the **`Current reposatory`** Button, then **`Add`**, and **`clone`**.<br>
And then select your Fork of the Beyond All Reason Reposatory. This will take a few minutes.<br>
<img src="https://github.com/user-attachments/assets/afb8e38d-7133-4aad-9578-75b79e25d3be" height="400">
<img src="https://github.com/user-attachments/assets/ab37cbfb-2bef-4aa1-942f-a35ef8974b5d" height="400"><br>
<sub>Graphics Design is my passion</sub>
<br>
<br>
Back in your File Explorer, Github Desktop created an extra `Beyond-All-Reason` folder that the game won't like.<br>
Rename The `Beyond-All-Reason` folder to `BAR.sdd` like its parent, and then drag it out so that it merges.<br>
This is as to remove it without accidentally missing the hidden `.git` file.<br>
Back to Github Desktop to point it to the parent BAR.sdd folder. There will be a locate button.

## 4. In Game Dev Mode

Launch the game as normal, leave the launcher config as normal set to `Alpha`.<br>
You will now see a new tab in the Settings panel, Open this `Developer` Settings Tab.<br>
Near the bottom set `Singleplayer` to `Beyond All Reason Dev`.<br>
<br>
If you go into singleplayer now, it will show the version as **`BAR $VERSION`** instead of the normal number of commits dash commit hash.<br>
If the **update** is shown as missing, it means your file structure is wrong somewhere.<br>
<br>
Launch the game, press enter, and type `/widgetselector` to add a widget selector to your **`F11`** key. Search for `Auto Cheat` and enable it.<br>
Now enjoy your local dev enviroment.

# Contribution Loop

todo: due time constraints.
mention to make new branches to work on, commiting, squshing commits, pushing, updating from master and making a pull request.


