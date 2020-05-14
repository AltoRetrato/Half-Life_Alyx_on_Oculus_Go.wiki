[Screenshots and illustrations soon!]

## TL;DR

* Be sure your PC can handle Half-Life: Alyx, you have an [ALVR supported GPU](https://github.com/polygraphene/ALVR/wiki/Supported-GPU) and good 5 GHz Wi-Fi
* Install [ALVR Client on your Oculus Go](https://alvr-dist.appspot.com/) and [ALVR server (portable) on your PC](https://github.com/polygraphene/ALVR/releases/tag/v2.3.1)
* Replace original (and buggy) `ALVR\driver\bin\win64\driver_alvr_server.dll` with this [driver_alvr_server.dll](https://github.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/raw/master/driver_alvr_server.dll) (after downloading it, right-click the DLL, select Properties, check Unblock)
* Install [FreePIE](https://andersmalmgren.github.io/FreePIE/)
* Use [Ric's_Half-Life_Alyx_FreePIE_ALVR_script.py](https://raw.githubusercontent.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/master/Ric's_Half-Life_Alyx_FreePIE_ALVR_script.py)
* Optionally, edit and use [ALVR_init.cmd batch file](https://raw.githubusercontent.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/master/ALVR_init.cmd) to launch at once everything you need to play.
* Enjoy!

## Full instructions

Install the [ALVR Client on your Oculus Go](https://alvr-dist.appspot.com/), then on your PC install [SteamVR](https://store.steampowered.com/app/250820/SteamVR/), [ALVR v.2.3.1](https://github.com/polygraphene/ALVR/releases/tag/v2.3.1) and [FreePIE](https://andersmalmgren.github.io/FreePIE/), following their own instructions. Be sure to follow the [ALVR FreePIE Integration](https://github.com/polygraphene/ALVR/wiki/FreePIE-Integration) instructions.

Replace `ALVR\driver\bin\win64\driver_alvr_server.dll` with the [driver_alvr_server.dll](https://github.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/raw/master/driver_alvr_server.dll) provided here - without it, you won't be able to pull or throw objects. After downloading it, right-click the file, select Properties and check Unblock. Be sure that SteamVR isn't running when you replace the file. Rename the original file to avoid overwriting it, just in case. If you'd rather build ALVR yourself, see [RemoteController.patch](RemoteController.patch).

At this point I recommend that you just try to start SteamVR and use ALVR. Please see the [ALVR documentation](https://github.com/polygraphene/ALVR/wiki) for details and [troubleshooting tips](https://github.com/polygraphene/ALVR/wiki/Troubleshooting). The only issue I had was some dropped frames that I fixed by either changing the Wi-Fi router settings or simply using another Wi-Fi router.

Another issue you might encounter is bad audio. In my case I had a 5.1 output selected by default, which apparently isn't supported by ALVR. Select a stereo audio output to solve this (in Windows 10, click the speaker icon in the systray and click on the audio device name to select another, if available). If that doesn't help, you can disable audio in ALVR and use your PC speakers. You can automatically change the audio output using the batch file I provided, but you will also need to download [NirCmd](https://www.nirsoft.net/utils/nircmd.html).

To play the game, you can manually follow these instructions (which I recommend for the 1st time) or use a batch file (see below):
* Select a stereo audio output device
* Start FreePIE
* Load and run Ric's_Half-Life_Alyx_FreePIE_ALVR_script.py in FreePIE
* Start ALVR on your PC
* From ALVR, click "Start server"
* Connect the Oculus Go to the same Wi-Fi /router used by your PC
* Start ALVR on your Oculus Go, then connect it using the ALVR interface on your PC
  * After they are connect, check on ALVR to automatically connect next time
* Start the game in SteamVR

To automate most of the above, download and edit [ALVR_init.cmd](https://raw.githubusercontent.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/master/ALVR_init.cmd) (setting the correct path for your files and optionally audio devices), then:
* Run ALVR_init.cmd
* Start ALVR on your Oculus Go
* When you're done, close the ALVR window on your PC to shutdown ALVR, FreePIE and SteamVR, and revert your sound device to your preferred one

Start the game and, on the 1st run, select "Options > Accessibility > Single Controller: ON", then select the single controller bindings. I also recommend that you create a binding to eject your gun magazine by holding the back button on the Oculus Go controller. Go to `Current binding > Edit > Weapon > (add new binding) Use as button > Hold = Eject Magazine`. You can alternatively use [F1] to simulate the "grip" button in the Vive controller to eject the magazine. You also need to enable "Options > Accessibility > Height Adjust: Crouch".