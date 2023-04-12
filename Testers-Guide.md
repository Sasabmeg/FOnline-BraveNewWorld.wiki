# FOClassic, GIT and YOU - How to test fresh versions using git

- **Fair Warning**
- **Installing Git / SourceTree**
- **Setting up git repo**
- **Pulling fresh version from dev**
- **Starting the server and client**
- **Make GitHub account to be able to comment to issues or start new ones**

## Fair Warning

- Learning git, while very beneficial, it's not easy and takes up quite some time. You will need a lot of patience in the first few years and it will drive you crazy for sure - but on the bright side, since you bother with FOnline anyways, going batshit crazy from different things should have diminishing returns ;)

## Installing Git / SourceTree

- Download at https://git-scm.com/download/win - latest common installer, no need for portable etc. Choose windows installer so it sets windows up, and enable most options, except experimental ones. The result should be that you can 'right click popup menu' in totalcommander -> 'git bash here' / 'git gui here' on the folder to open a git console.
- It is important to be able to use the git console, it supports most unix/linux commands, windows bash commands but whenever you use git, you will prefix your command with 'git'
- Download SourceTree at https://www.sourcetreeapp.com - simply use windows version, it's straightforward to use, once you have your git folder with code inside, you can just add a new repo on top bar, navigate to folder, it should tell you that this folder is a git folder and accept. 
- If you set up git for the first time, it may ask you for a user name and e-mail that it will use as your signature. This procedure might change from time to time, best is look at a quick git guide to set that up, like: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
   - I suggest to use Notepad++ as your editor, but note that I never have to use it, as I type commit messages into the command or use graphical interface.

## Setting up git repo

- You usually set up a git repo either by using 'git init' or 'git clone' commands.
- Go to the source and copy the SSH link to be ready to clone
![image](https://user-images.githubusercontent.com/12457978/231434272-914dc007-b7b5-4467-ba96-39cd2860ec0d.png)
- Open 'git bash' with right click in TotalCommander
![image](https://user-images.githubusercontent.com/12457978/231433848-3eb50716-9f23-4a67-a5ec-f323b5378279.png)
- Issue 'git clone git@github.com:Sasabmeg/FOnline-BraveNewWorld.git' command there 
- Fix possibly missing data files:
   - If '/PReloaded/Client/data/base.zip' is missing or it's size in unusually small, navigate to it and download separately from here: https://github.com/Sasabmeg/FOnline-BraveNewWorld/blob/dev/PReloaded/Client/data/base.zip
   - The fallout.dat file will be missing due to copyright concern, so that file you will need to use from Reloaded: S2 ( https://forum.fonline-reloaded.net/index.php?topic=9569.0 ) or other version of FONline otherwise client will not start. Just copy them to '\Preloaded\Client\' folder.
- Navigate to the cloned version in your git bash window and issue a 'git status' command to check if worked  
![image](https://user-images.githubusercontent.com/12457978/231440266-8f721068-e601-4fe8-9adc-de84b3677cc3.png)

## Pulling fresh version from dev

- Pulling fresh versions via git commands from git bash:
   - Next is try 'git pull', by default this should say 'Already up to date', but once there are new changes, it should download them and add them to your version.
   - Most stuff that is user local settings should be ignored by git, in case some files are not, don't be alarmed that you have changes as a tester, you can just discard them before new pulls. Unless of course you made changes on purpose and want to commit them, or make a pull request later. But for testing only pulling fresh is required.
- Pulling fresh versions and overlooking changes via SourceTree:
   - You should add the repo in SourceTree on the top tab '+' icon: 
![image](https://user-images.githubusercontent.com/12457978/231443990-eb7f1d5b-aeb4-4611-9bb3-cb4256190c3a.png)
   - Note: check the small letters under the folder that says this is a git repo before adding it
   - Look around, use F5 to refresh if it doesn't auto refresh, should be trivial from here.


## Starting the server and client

- This should be covered on fodev.net in the Basic Tutorials by me at https://fodev.net/forum/index.php/topic,29789.msg260841.html#msg260841 , but what you need to do is skill the download part as this was covered with instructions above, just start the server, wait for it to finish starting, then run client, make new character and start testing. You might need to allow the server in the Windows Firewall/Defender when it pops up.

## Make GitHub account to be able to comment to issues or start new ones

- Join github at https://github.com/join 

***

Fallout Classic Online - Brave New World by Sasabmeg/Slowhand