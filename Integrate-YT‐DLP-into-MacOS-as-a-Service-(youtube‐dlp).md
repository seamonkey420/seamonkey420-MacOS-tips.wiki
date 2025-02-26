This quickie will show how to integrate youtube-dlp (aka YT-DLP) into your MacOS right click > services menu! Very handy, lets you highlight any youtube url and choose services > open YT-DLP and it will have the dialog box with url ready to download!  This is a pretty easy one too.

### Function:  Open dialog box to enter Youtube video/playlist URL to download and then open folder of download videos.

* Install yt-dlp via brew.  (https://formulae.brew.sh/formula/yt-dlp#default)

* Install ffmpeg via brew. (https://formulae.brew.sh/cask/ff-works#default)

* Create a folder where you want youtube videos downloaded to, i made a YT-DLP folder in Download for now.

* Open up Automator, Create a new Quick Action.

https://formulae.brew.sh/formula/yt-dlp#default

* First add "Ask for Text" by clicking and dragging into the workflow window.

<img width="373" src="https://github.com/user-attachments/assets/b3f4288e-b5b7-4944-a666-beaed06db326" />

<img width="700" alt="image" src="https://github.com/user-attachments/assets/defd3739-08e6-409b-9a86-e234c4cb47b4" />

* Fill in the text to something like Youtube URL to Download?, etc.

* Next, we need to add a "Run Shell Script" action.  Drag it over and then paste the below code in. You will need to update it to your setup (mainly just the download url twice).  Be sure to replace **username** with your **username**!

<img width="373" alt="image" src="https://github.com/user-attachments/assets/915d3bca-be10-4e4c-bde0-64d6ad859ed3" />

<img width="700" alt="image" src="https://github.com/user-attachments/assets/431f2a11-19ec-464c-9a9b-65bd373f0b33" />


`for f in "$@"; do

/opt/homebrew/bin/yt-dlp --geo-bypass-country US --embed-thumbnail --add-metadata --compat-options embed-metadata --ffmpeg-location //opt//homebrew//bin//ffmpeg -P "/Users/username/Download/YT-DLP" "$f"

open "/Users/username/Download/YT-DLP"

done`

![image](https://github.com/user-attachments/assets/5c0218fc-6c56-4278-8024-72acb77efc90)

Now we can close and save it. Give it a useful name (ie Open YT-DLP) and it will show up in services!

Now just highlight any youtube url you want to download, right-click > services > Open YT-DLP

![image](https://github.com/user-attachments/assets/af018c81-06ca-4371-be2b-a32844010827)
