### Just a quick guide on how to get EA App working in Heroic and also how to install individual EA Games in Heroic.

**will leave up for now. Feb 25, 2025 as of MAY 6, 2025; THIS DOES NOT WORK ANYMORE. WHISKY DEV stopped developing whisky. If i find any work around, they will be posted here. leaving this up for historical purposes.**


Hello all, just wanted to make a note that the EA App (windows) is working for me in Heroic 2.15.2 and Wine Crossover 23.7.1.1-1 and Whiskey. I can install my EA games and play in Heroic finally! The last few days i finally got some time to tinker and setup my Heroic install. One thing i really wanted was to be able to play a few of my EA Games i had but couldn't get the EA App to install in Whiskey or in Heroic and really couldn't find any newer related guides/notes. So today i decided to start from scratch and finally got a working solution to be able to install and run EA Games in Heroic and also have EA background services running for online (at least worked for NFS Heat when i tested). Main thing was to use whiskey wine to run preinstall ea app installer in heroic when setting up the new game, and then use crssover wine to run once game is setup. its a bit clunky but seems to work! Here is the process i used to get it all going if anyone else is having issues. Verified it works with my Need for Speed Heat (online even connects).

### Installing EA App in Heroic: 

* Install Whiskey 2.3.4 
* Have latest Heroic Launcher installed
* In Heroic, create new game, use wine crossover as wine version (i also have whiskey installed in macos too)

![image](https://github.com/user-attachments/assets/95357e0f-e31c-4d2e-87c5-6923e5f623c6)

* Run exe pre-install, choose the EAappInstaller.exe (get latest from ea)It will load up the EA App installer, click Install. It will do some installing and you'll see some popups. Once it loads to a blank black screen, force quit wine64-preloader in  macos. (We need to use the d3dcompiler_47 dll to show the dialog but you can't do that until you have the app/game installed in heroic)

![image](https://github.com/user-attachments/assets/1797afaf-ce90-4f92-adfc-f4a65efb902d)

![image](https://github.com/user-attachments/assets/c70a79c1-d915-4da7-ad69-83ca2a2b84a9)

* In the new game window, point the exe to the eadesktop.exe app and click on finish

![image](https://github.com/user-attachments/assets/e9a6db9b-faa2-4d7d-aa15-ef309fc002ef)

### Fixing EA App after Install:

* In Heroic, right click on the EA App, go to Settings. At the bottom click on winetricks, then install the d3dcompiler_47 and dotnet48 in winetricks, the dotnet48 will take a few minutes and may show some errors, let it run until you see it shown in the "Installed Components" at the top.
![image](https://github.com/user-attachments/assets/e119f888-cf8b-461f-ba24-d66f9b536154)

* In the settings screen, make sure the wine crossover 23.7.1.1-1 for crossover/wine version is set, also check the "auto install/update dxvk on prefix"

![image](https://github.com/user-attachments/assets/4e9c40bc-9614-4901-86e0-7d81edfe5557)

* Launch ea app in heroic, it will go through and do a repair on the install and this time it should actually load the ea desktop app. The d3dcompiler_47 is needed to display that dialog window and heroic's pre-installer doesn’t allow us to add that dll so this seems to work around it!!

* Once the EA App actually opens, login and let it load the launcher/desktop.  You can now choose to download/install in the EA App!!  I use this intial EA App prefix folder as a basis for making new EA Games.  
* Start installing EA Games via the EA App and to run them just load up the ea app in heroic and choose the game via the ea launcher/desktop.  See below if you would like to make each game its own heroic app/seperate prefix for each

### Making EA Games their own app (not running the ea launcher to run) in Heroic:

* Now go to where you have your prefixes saved. If you named your app EA App, copy that folder to a new folder as a backup. Recommended to do this prior to installing any games!

* Open Heroic, open the EA App, login and install the game you want in Heroic.  Once installed. Quit and Close out of the EA App.  Close out of Heroic.

* Go to where you have prefixes installed, rename the EA App to the game name (ie Need for Speed Heat).

* Open Heroic, Add New Game

* Name it same as folder (ie Need for Speed Heat)

* Let icon download/parse

* Choose wine options, choose the crossover wine and then for prefix folder it should already have our game listed, if not browse to the prefix folder we copied and renamed

* Choose the exe that launches game (ie c:\program files (x86)\EA Games\Need for Speed Heat\NeedForSpeedHeat.exe
* Click Finish.

* You should now be able to launch your game w/ea app running in background! If you want to do another game, just copy the ea app prefix and load up ea app in heroic, then install new game in ea launcher. Close app, rename folder to game name, re-add into Heroic.

I have confirmed this working so far with NFS Heat and Madden 22. I will try a few other games later tonight.  Let me know if this worked for ya or not.

![image](https://github.com/user-attachments/assets/f3e46ff4-3e43-4dfd-8eea-8e7e89506e5d)

![image](https://github.com/user-attachments/assets/feb6b43e-76f8-4c3c-bac7-07ef80f4a5fa)