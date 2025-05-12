# Warning: WIP
# Introduction 
This Guide will teach you how to Open and Test changes that need approval and/or testing on your computer in your game.<br>

It will cover setting up your game for testing pending changes so that you may easily switch to them in the future.<br>
It DOES NOT set up your game for contributing back into it, only for testing, for Contributing see: [GitHub Desktop Guide](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5).<br>

Once set up it will take your aproximetly 4 clicks to switch to someone's pending changes.

<details>

<summary><b>[EXPAND]</b> <h2>Switching to someone's changes AFTER setup</h2></summary

Once you have Github Desktop setup, repository downloaded locally and devmode.txt enabled.<br>
You may switch to someone's changes by opening Github Desktop, going into the Current Branch menu, Pull Requests, and selecting their PR.<br>
<br>
If you changed your Singleplayer back to normal "Beyond All Reason" then make sure to set it to "Beyond All Reason Dev" under the main menu Settings, Developer.<br>
You do not need to restart your game, starting a new Skirmish match will load with the new/changed content, but will not update the Adv Options Skirmish Panel.
<br>
If the person requesting testing has not made a PR, ask that they make one, either a draft PR if not ready or a normal PR.<br>
<br>
![image](https://github.com/user-attachments/assets/ab3e538a-44ac-4666-ab08-fb55cb91dbc0)

</details>


# Initial Setup

## Step 1: Download GitHub Desktop
Download Github Desktop:<br>
https://desktop.github.com/download/ <br>

&emsp; This is a user interface that will simplify the ussage of git to a few clicks.<br>
&emsp;  You **do not** need an account.

## Step 2: extra files and folders
Open the Game launcher, and press "Open Install directory"
![image](https://github.com/user-attachments/assets/d8ef5c97-503c-4dce-80fc-2db4e3966bd5)
<br><br>
In the first folder that the launcher opens, `\Beyond-All-Reason\data` create a text file named devmode.<br>
It should quite literally be a text file named `devmode` or if you have file extensions enabled and visible: `devmode.txt`<br>
<br>
Then create a new folder named `games`<br>
And another folder in `games` called `BAR.sdd`<br>
Copy the filepath of this `BAR.sdd` folder, you will need it in Github Desktop.

## Step 3: clone the BAR repo
[IMG NEEDED]<br>
<br>
Back in Github Desktop Select:<br>
*****
**NEW USER:**<br>
&emsp; 1. "Clone a repository from the Internet..."<br>
&emsp; 2. from the right half of the window<br>
&emsp; 3. Then fill the URL Tab as follows:<br>
&emsp;&emsp;&emsp; `Repository URL or GitHub username and repository`:<br>
&emsp;&emsp;&emsp; `https://github.com/beyond-all-reason/Beyond-All-Reason`<br>
&emsp;&emsp;&emsp; `Local path`:<br>
&emsp;&emsp;&emsp; `<Your BAR.sdd path here>` **<- MAKE SURE IT ENDS IN BAR.sdd**<br>
*****
**RETURNING:**<br>
&emsp; 1. In the top left click where it says "Current repository"<br>
&emsp; 2. "Add", "Clone Repository", and then "URL"<br>
&emsp; 3. Then fill the URL Tab as follows:<br>
&emsp;&emsp;&emsp; `Repository URL or GitHub username and repository`:<br>
&emsp;&emsp;&emsp; `https://github.com/beyond-all-reason/Beyond-All-Reason`<br>
&emsp;&emsp;&emsp; `Local path`:<br>
&emsp;&emsp;&emsp; `<Your BAR.sdd path here>` **<- MAKE SURE IT ENDS IN BAR.sdd**<br>
*****
## Step 4: Switch Singleplayer to Dev
Next you will switch your singleplayer to use the BAR.sdd folder, to do this:
1. Open the Game
2. In the Main Menu go to Settings
3. Under Settings, the new Developer Tab.<sup>[[1]](#footnote1)</sup>
4. Scroll to the bottom<br>
    Set Singleplayer to: "Beyond All Reason Dev"<br>

Once the above are done you will be able to play whatever branch is selected in your Singleplayer.<br>

## Step 5: Open Skirmish
Your game version should now show up as BAR $VERSION 
Launching it now will play whatever branch you have selected in Github Desktop
If your update is missing your BAR.sdd is wrong.<sup>[[2]](#footnote2)</sup>



<br><br><br><br><br>
*****
# Common Issues:

<a name="footnote1"></a> 1. **If you do not see Developer tab under Settings:**<br>
&emsp; Are you in the Main Menu, not in match settings<br>
&emsp; Did you put a text file named devmode in your `beyond-all-reason/data` folder

<a name="footnote2"></a> 2. **If your skirmish shows Missing Update:**<br>
&emsp; Verify your `BAR.sdd` path, it should be something as follows:<br>
&emsp; `.../beyond-all-reason/data/games/BAR.sdd`<br>
&emsp; In addition in the BAR.sdd folder should be a lot of loose files.<br>
&emsp; If There is a single beyond-all-reason folder in BAR.sdd:<br>
&emsp;&emsp; Rename the child beyond-all-reason folder of BAR.sdd to BAR.sdd and drag it out to merge<br>
&emsp;&emsp; <ins>Do not simply drag everything out in case you have Hidden Files set to Hidden.</ins>
