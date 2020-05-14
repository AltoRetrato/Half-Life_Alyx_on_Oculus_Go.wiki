To play the game on the Oculus Go, you will need:
* 💻 [Half-Life: Alyx](https://store.steampowered.com/app/546560/HalfLife_Alyx/) and a compatible PC running Windows and [SteamVR](https://store.steampowered.com/app/250820/SteamVR/).
* 🥽 Oculus Go (might also work with a Gear VR, but I haven't tested it).
* 📡 A 5 GHz Wi-Fi router or USB Wi-Fi dongle adapter, or a USB to Ethernet compatible adapter (not tested).
* 💎 [ALVR](https://github.com/polygraphene/ALVR/) v2.3.1, a free, open source software that allows Gear VR, Oculus Go and Oculus Quest to play SteamVR games.
* 🐞 The latest stable release of ALVR can't detect the "flick of the wrist" (or "flick of hand") gesture, required to use the gravity gloves. I've provided a new [driver_alvr_server.dll](https://github.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/raw/master/driver_alvr_server.dll) that solves this (thanks to information provided by @dnnkeeper).
* 🖥 A nVIDIA GPU which supports NVENC or an AMD GPU which supports AMF VCE (see [ALVR supported GPUs](https://github.com/polygraphene/ALVR/wiki/Supported-GPU)). I tested only on my nVIDIA GTX 1660.
* 🕹 [FreePIE](https://andersmalmgren.github.io/FreePIE/) (Programmable Input Emulator), also free and open source.
* 📜 The FreePIE script provided here: [Ric's_Half-Life_Alyx_FreePIE_ALVR_script.py](https://raw.githubusercontent.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/master/Ric's_Half-Life_Alyx_FreePIE_ALVR_script.py).
* 📜 Optionally, download and edit the [ALVR_init.cmd batch file](https://raw.githubusercontent.com/AltoRetrato/Half-Life_Alyx_on_Oculus_Go/master/ALVR_init.cmd) to make launching and closing all software much easier and faster.
* ⚙ Since Oculus Go doesn't have enough buttons, you will have to use the keyboard for a few functions. Optionally, you can use a Gear VR controller instead, but this requires a Bluetooth adapter that supports BLE devices.