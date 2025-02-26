### Multi-Output Audio Devices and MacOS:

What is and why would i ever consider this?  Multi-output audio devices in MacOS basically let you control multiple devices as one. For example, I have two identical monitors that have built-in speakers and both have DDC controls that can be used by BetterDisplay (app that lets you tweak monitors in macos, recommended!!).  Or two other connected audio devices that you want to use at the same time either as the same channels or seperate.  For me I wanted to have my left monitor speakers be left channel and right monitor speakers be right channel and create a quasi-stereo setup.  So how do we do this? It's actually very easy once you know where to set it up and what app to use to control it.

![A50F5F2E-3A06-4EA0-862C-31F5EBCFFA4A_1_105_c](https://github.com/user-attachments/assets/6e672420-43af-4164-a2ee-113547c2838e)

### Setup:

Open up the Audio MIDI Setup (Applications > Utilities).

Click the + in the lower left to create a new device, choose **Create Multi-Output Device**.

<img width="345" alt="Screenshot 2025-02-25 at 6 21 12 PM" src="https://github.com/user-attachments/assets/db5b4209-c066-446d-98f6-dc8ed1d73db0" />

You can click on the name to rename it.  On the right pane, click on the devices you want to include. You can choose to use drift correction or not (read more about it [here](https://apple.stackexchange.com/questions/59390/what-is-sound-drift-correction-on-os-x-and-how-should-i-use-it))

![image](https://github.com/user-attachments/assets/4c750c6d-3c53-412c-aebd-e388ee10a180)

Click on the Configure Speakers button, this lets you assign a specific channel to each device. 

![image](https://github.com/user-attachments/assets/096772e5-2ddf-4e99-9ba8-fefe472557b2)

Finally, go to System Preferences > Sound and set the Multi-Output Device as our outpout device.  MacOS should now be outputting all audio through said devices. 

![image](https://github.com/user-attachments/assets/3447c625-e214-4f9a-bb23-e9760da1f683)


Now if you want to also control both devices at the same time, i use BetterDisplay.  

For my setup, I first had to enable DDC controls (lets me control my monitors controls for volume, contrast, etc).

![image](https://github.com/user-attachments/assets/c38c821c-a4d0-4c96-b368-9428d15a9e7b)

Then click on the Volume Control button.  Scroll to the bottom, put in the name of the multi-output device name here 

![image](https://github.com/user-attachments/assets/2d6aeef2-28ab-48b2-a0bd-d2099aac8eaf)

Do this for the other monitor.

Next, I create a display group so that my settings are synced between each monitor and are the same as each other along with volume.

![image](https://github.com/user-attachments/assets/445814bf-1b73-436d-b5f8-3ddfa4cf78ba)


I then set the display group to sync settings and also volume/mute and auto update every 10 secs.  this will keep both monitors volume in sync and identical (before doing this, my volume would change for the monitor i was on when i changed volume).  so if i'm on my left screen and increase volume, both monitors increase. :)


![image](https://github.com/user-attachments/assets/9a8efe7f-4240-4a75-b31d-affcecb93a8a)
