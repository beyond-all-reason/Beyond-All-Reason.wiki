# Introduction

This guide aims to explain the two core parts of contributing to the bar game as simply and in a step by step method as possible.<br>
It is split into two parts, **the inital setup that you should only ever need to do once**, and the repeatable contribution loop.<br>
<sub>*and Useful Tools.</sub>

## TABLE OF CONTENTS
### [1. Setting Up w/ Github Desktop](<https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#setup-w-github-desktop>)
### [2. Useful Tools, Links, & Commands](<https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#useful-tools-and-links>)
### [3. Contribution Loop](<https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#contribution-loop>)

<br><br><br>

***

# Setup w/ GITHUB DESKTOP

You will need a **github** account, make sure you are signed in, and if you don't have one create one now.<br>
<br>

## 1. Creating a Fork

You will now create your own online copy of the game, to do so, press the following link,<br>
And tick "**Copy the** `master` **branch only**".<br>
Create Fork: https://github.com/beyond-all-reason/Beyond-All-Reason/fork
<br><br>
This copy you are allowed to edit, and it is from it that you will make requests to add back to the core game repository (copy of game files).<br>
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
As well as to backup your work online, and more easily colabarate on the same mutli file project with other.<br>
<br>

## 3. Preparring your local files

Now you will make a local copy of your online fork, so that your game can read it, and so that Github Desktop can see the changes you make.<br>
<Br>
Open Your File Browser, and navigate to your game's folder.<br>
<sub>(you can do so via the game launcher if you don't know where you saved it)</sub><br>
Then go to the `data` folder <sub>(the launcher's landing point)</sub>, and then create two things:<br>

- A textfile named `devmode`, or `devmode.txt` if you can see file extensions
- A folder named `games`

In the `games` folder create another folder named `BAR.sdd`, note the `sdd`, not to be missread as `ssd`.<br>

### Downloading Your Fork:

<details>

<summary> <h4> [EXPAND] New Github Desktop Users </h4> </summary>

If you are a new user you will have a List of Your Repostatories on the Left Half of the UI.<br>
- Select your fork of the repository: "`your_name/Beyond-All-Reason`", and press `Clone your_name/Beyond-All-Reason`.<br>
- Set the Path to your **`BAR.sdd`** folder, **But make sure to remove any trailing '`\Beyond-All-Reason`'**.

<img src="https://github.com/user-attachments/assets/b2b55fc7-5abd-4366-93f5-fd7b4e24fdf6" width="490">
<img src="https://github.com/user-attachments/assets/ab37cbfb-2bef-4aa1-942f-a35ef8974b5d" width="390">

<br><br>
Your download should look something like this, Good Job! (this may take a few mintes)<br>

![image](https://github.com/user-attachments/assets/289f66af-b31b-4dde-830d-bde5d192d879)

<br>

- **Afterwards Select:** "To Contribute to the parent project".<br>

</details>

<details>

<summary> <h4> [EXPAND] Returning Github Desktop User </h4> </summary>

- In Github Desktop Press the **`Current repository`** Button, then **`Add`**, and **`clone`**.<br>
- In the Clone menu: select your Fork of the Beyond All Reason Repository, and set your path to your **`BAR.sdd`** folder.<br>
- **Make sure to remove any trailing '`\Beyond-All-Reason`'** from the file path.
<img src="https://github.com/user-attachments/assets/afb8e38d-7133-4aad-9578-75b79e25d3be" width="490">
<img src="https://github.com/user-attachments/assets/ab37cbfb-2bef-4aa1-942f-a35ef8974b5d" width="390"><br>
<br>

- **Afterwards Select:** "To Contribute to the parent project".<br>

</details>

<details>

<summary> <h4> [EXPAND] Verifying File Path </h4> </summary>

If you accidentally didn't remove the trailing `Beyond-All-Reason` folder, rename it to `BAR.sdd`,<br>
then drag it out into the games folder, as to not accidentally miss any hidden files such as the "`.git`" folder.<br>
Lastly, when Github Desktop complaints point it to the only `BAR.sdd` folder.<br>
<br>
To verify Your File Path, you should be able to find the following structure:<br>
`C:\ [..] \Beyond-All-Reason\data\games\BAR.sdd\.github`<br>
<br>
If you aren't seeing the developer tab in the main menu settings, and/or your singleplayer shows Update as Missing. Then verify that the folder you think your BAR is in is the one that BAR has been updating to and using. To do so open the folder via the launcher.

</details>

<br>

## 4. In Game Dev Mode

Launch the game as normal, leave the launcher config as normal, set to `Alpha`.<br>
<br>
You will now see a new tab in the Settings panel of the main menu, Open this `Developer` Settings Tab.<br>
Then near the bottom you will find a `Singleplayer` optinon, set it to `Beyond All Reason Dev`.<br>
<br>
Now if you go into skirmish singleplayer now, (it may take a minute or two after pressing the button) it will show the version as **`BAR $VERSION`** instead of the normal: BAR-(number of commits)-(commit hash).<br>
<br>
If the **update** is shown as missing instead of Ready, it most likely means that your file structure is wrong somewhere, or that you have two game folders, and the game isn't using the one you thought.<br>
See the following link header for common mistakes, or ask in our Discord for extra Help<br>

- **[Veryfing File Path](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#-expand-verifying-file-path-)**

Launch the game, press enter, and type `/widgetselector` to open and add the widget selector to your **`F11`** key.<br>
Next in this widget selector Search for `Auto Cheat` and enable it.<br>
Now enjoy your local dev enviroment.<br>
<br>
See Next: [Useful Tools, Links, & Commands](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#useful-tools-and-links) <br>
See Next: [Basic Contribution Loop](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Contributing-With-Github-Desktop-like-i'm-5#contribution-loop)

<br><br><br>

***

# Useful Tools and links

## Useful Commands And Widgets

## Widgetselector & Autocheat

If you haven't previously enabled the widget selector and auto cheat, you can do so as such:<br>
In a game match, press enter and write: `/widgetselector` to open and add the widget selector to your **`F11`** key.<br>
Next Search for `Auto Cheat` and enable it. This will automatically run the `/autocheat` command in your singleplayer dev<br>
<br>

### Useful commands:

**Press Enter, and write any of the following.** it mostly doesn't matter if the normal ui crashed or not.
<br>`/cheat` : enables cheats.
<br>`/nocost` : disables build costs, both time and resource, breaks some minor things.
<br>`/give resourcecheat` : gives a resource generator and storage so that units still take time to build.
<br>`/give internal_unit_name` : spawns in a unit at mouse cursor
<br>`/give [amount] unit [team]` : above + amount, teams start at 0, zero being most likely you, in a 1v1 team 2 is gaia
<br> You can find internal unit names here: [[English Unit Names File]](https://github.com/beyond-all-reason/Beyond-All-Reason/blob/master/language/en/units.json) or here for non-english [[Languages]](https://github.com/beyond-all-reason/Beyond-All-Reason/tree/master/language) / units.json
<br>`/luarules reload` : force restart game rules in case they broke
<br>`/luaui reload` : restart the ui
<br>

## [[Visual Studio Code]](https://code.visualstudio.com/download)

The game side code, not engine, is writen primarly in **LUA** and **OpenGL**.<br>
VSCode can support markdown (colored highlighting) for both of these via extensions.<br>
These extensions can be downloaded and installed using the build in market for free, we recommend:

- Lua, BY sumneko, Lua Language Server coded by Lua

To best use this Editor:<br>
`-   `right click on your BAR.sdd folder, and press the new option: **`Open with Code`**.<br>
`-or-`In Github Desktop go to **`Repository`** in the top menu bar, and **`Open in Visual Studio Code`**.<br>

<br><br><br>

***

# Contribution Loop

## Basic loop

<details>

<summary> <h4> [EXPAND] Basic Flow Graphs </h4> </summary>

```mermaid
flowchart TD

subgraph IDEA["Entry Point"]
direction LR
  NEWIDEA["New Idea"] --> UIDAE["Make Suggestion
In Discord Thread"]
  UIDAE --> NO["Denied"]
  NO --> SAD["It Happens"]
  ISSUE["Spot Issue"] --> FIX["I Want To Fix It"]
  ISSUE --> NOFIX["I don't know how to fix it"]
  NOFIX --> TICKET["Make / Revive
Github Issues Ticket"]
  UIDAE --> YES["Approved"]
  YES --> MAKE["New Brach"]
  FIX --> YES
  
end

subgraph WORKFLOW["New Branch Workflow"]
direction LR
    A["New Branch"]
    B["Do Work"]
    C["Commit"]
    D["Push"]
    E["Squish
To Clean Up
History"]
    F["Open Pull Request
(If Haven't Made One)"]
    G["Get Feedback"]
    H["🎉Merged🎉"]
    A-->B
    B-->C
    C-->D
    C-->B
    D-->B
    D-->E
    E-->F
    F-->G
    G-->B
    F-->H
end

IDEA --> WORKFLOW
```


</details>

### Start

1. **Branch:**<br>
    - You make a new branch for every change, addition, or a fix, that you want to implement

    **HOWTO:** To make a new Branch, press the branches button in the top bar, and press New Branch.<br>
<img src="https://github.com/user-attachments/assets/7002bc35-541f-452e-9d7c-011902cdbe9e" width="680">
<br>

### Work Loop

1. **Commits:**<br>
    - Make your changes: at every milestone where the code works, or checkpoint state that you may wish to go back to.<br>
    - A Commit message should be of what was done to the files, or what it achives. E.G. "Removed redundent checks" or "Enables Legion by Default"<br>
    - Before Commiting, check the preview list to make sure that all the relevant files are ticked, you can even unselect specific lines, to for example exlcude code you've been using from the commit, without having to delete it locally.

    **HOWTO:** Commit Message and Commit Button is at the bottom of the Left Hand Changes Panel in Github Desktop.<br>

2. **Push:**<br>
    - How often you push is up to you, but if you push before the thing is ready it will make **squishing** (next step) a bit akward (socially, not practically), as you will have to force push which alters published history, tho it is nothing to fear.<br>
    - You should aim to Push when a feature is complete, preferably squish beforehand.<br>
    - OR when you feel unsafe not having your commits backed up.<br>
    - OR when you wish for someone else to take a look at your code with relevant context and information.

    **HOWTO:** The Push button is contextual, it will apear when you have commits to the right of the Branches Button.<br>
    Before you push, is your commit history messy? If yes Clean it up via squishes (next step).<br>

3. **Squish:**<br>
    - You should squish when a Feature or goal is complete, from many commits into One of Few. Typically only if your commit history has been messy, or if you wish to amend a commit (there is a dedicated ammend button for the last not pushed commit, right click the commit in history)

    **HOWTO:** You can Squish By selecting several commits in the Left Panel Set to History, and right clicking.<br>
    Select multiple commits VIA: Shift + Click: Selects all between A and B, Ctrl + Click: Adds or removes the clicked to selection.<br>

### Ending

1. **Pull Request:**<br>
    - You will want to make a Pull Request Once your feature is complete and you want to add it to the core game, or if you want others to feedback on it you will make a Draft Pull Request (made same as normal PR, but at the create pull request button has a dropdown list)

    **HOWTO:** To make a Pull Request (PR) you can either go to the website of your fork, Github will suggest that you make a PR in a largeyellow box, or in Github Desktop, in the top **Menu Bar** select **Branch** (alt + B), not the Branches Menu, and the last option says: Create Pull Request (opens website).<br>

2. **Review:**<br>
    - A fellow Contributor, Core Team member, or Admin will hopefully review your PR, if it is all good they will either **approve** it, or if within their power and area **Merge** it. If approved, not merged it will get merged by another Core Team member or Admin.<br>
    - We aim to review Pull Requets on Thursdays.

    **Alternativly:**<br>
    - Alternatively, your PR may have **Changes Requested** (or unlikely rejected and closed). This feedback will be visible on the PR page and/or within the Files Tab of the PR page within the context of the code. If this happens You should itterate on the feedback, commit, and push, tho at this stage squishing **PUSHED** is not recommended as to let the reviewers compare the changes.<br>
<br><br>

## Reviewing Other PRs & Collaboration

### Opening & Reviewing a Pull Request

PRs can be found here https://github.com/beyond-all-reason/Beyond-All-Reason/pulls
<br><br>
To TEST a Pending Pull Request on your machine, you can set your local Github Desktop to the pending PR.<br>
**HOWTO:** Select the branches menu at the top, swith the tab to "Pull requests", and select the relevant PR.<br>
<br>
Afterwards, on the website you can either comment on the pr, or provide a proper **Blocking**, **Neutral**, or **Approving** Review.<br>
**HOWTO:** To make such an offical review, you need to switch to the Files Changed of the PR, where you'll be able to mark specific code to request a change, or mark the PR as approved and tested by you.

### Opening Someone's NON-PR Branch

You can pull Branches from someone else's Fork, unfortunately to do so you have to perform some Command Line Activity.

1. Get the link to their Repository.<br>
    This will typically be: `https://github.com/` + `<Their Github Name>` + `/Beyond-All-Reason`

2. Open The Command Line<br>
    Press the Top Menu Bar of Github Desktop, Repository, Open in Command Prompt.

3. Select a synonym or name.<br>
    For how you will want to refer to their reposatory, this can be a nickname, their name, whatever.<br>
    Simply replace the <nickname> parts of the commands with it

4. Enter the following Commands<br>
    This will track, sync, and add their branches to your Github Desktop's branches menu<br>

```
git remote add <nickname> <reposityory_link>
```

```
git fetch <nickname>
```

You will now see their branches as options to swap to.<br>

5. To untrack them later:

```
git remote remove <nickname>
```

<br>

**EXAMPLE git remote add**:

```
git remote add robert https://github.com/robertthepie/Beyond-All-Reason
git fetch robert
git remote remove robert
```

<br><br>

***

todo: what was i doing here?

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

Your repository has something called Branches, you should make a branch for every individual idea, addition, or fix.<br>
You don't want to be working on your master branch, sometimes called main. This is as instead each branch will be something you might delete if it is no longer need after it is merged into the game.<br>
<br>
To create a Branch, press the **`Current Branch`** button,<br>
it will have the name of the current branch under it so might say "current branch master"<br>
<br>
Then press **`New Branch`**, and give it a name that vagely describes the feature, idea, or fix, or don't.

### Commits


todo: due time constraints.
mention to make new branches to work on, commiting, squshing commits, pushing, updating from master and making a pull request.


