# Basic Sentence Mining Setup

## Text Hooking Basics

The first thing we need for GSM/Flash Card Creation is text from games. Here are some options of getting Text from Games.
 
- [Agent](https://github.com/0xDC00/agent) - Conventional Games + Nintendo Switch Emulation
- [Textractor](https://github.com/Artikash/Textractor) - For a lot of VNs
- [LunaTranslator](https://github.com/HIllya51/LunaTranslator) - Lots of games supported, questionably safe to install(?)
- [GSM OwOCR](https://www.youtube.com/watch?v=a9luoVMArP0)

All of these can either output text from games into either your clipboard and/or send text to a websocket endpoint.

## Flashcard Creation

GSM does not create flashcards, so you need a way of doing that.

Here are a few ways you can view the Game's Text and create flashcards.

With [Yomitan](https://github.com/yomidevs/yomitan):

- [GSM Texthooker](http://localhost:55000/texthooker) - GSM Needs to be running
- External Texthooker - A popular one is [renji's](https://renji-xd.github.io/texthooker-ui/).

![image](https://github.com/user-attachments/assets/f1c8d1cb-9ea9-45b7-8b70-3b93e6bdeb57)

Other Options:

- [JL](https://github.com/rampaa/JL) - A standalone program for lookups. Can also create flashcards.

![image](https://github.com/user-attachments/assets/cde026c3-24ae-4518-9f90-7ada60b72ed3)

# GSM Install

Grab the latest Installer `https://github.com/bpwhelan/GameSentenceMiner/releases` and run it. 

It will install everything for you, including:

- Python
- GameSentenceMiner Python Package and it's dependencies
- OBS
- FFmpeg

It will also do some basic config setup for you in both OBS and GSM, but there are a few settings I want to also explain in the next section.

# GSM Setup

## OBS

Some of these settings are configured by me during installation, so you shouldn't have to change much.

1. Go to Settings > Output > Replay Buffer, and make sure OBS Replay Buffer is enabled, I recommend setting it to 60–120 seconds, but shorter and longer buffers should also work.
2. Set Scene/Source. I recommend using "Game Capture" with "Capture Audio" enabled. Make sure to mute desktop/microphone as to not overlap these audios with Game Capture's audio.
    1. If "Game Capture" does not work, use "Window Capture".
    2. I recommend having a Scene PER Game, with the name of the scene labeled as the game, this makes it easier for the
       script to know (with a config option) what game you are playing.
3. In Output settings, set "Recording Format" to mkv, and "Audio Encoder" to opus. Alternate audio encoder settings are supported, but will be re-encoded to Opus by default.

Here are the settings I use in OBS. Make sure the recording's folder is the same as the "folder_to_watch" in the config, which you will see in the next section.
![image](https://github.com/user-attachments/assets/0056816d-af3c-4a3c-bc6a-4aff5c28cadb)
![image](https://github.com/user-attachments/assets/dd2f95a6-f546-41d9-8136-de7b1b035a5d)

GSM Can now setup scene and source for you. This is now recommended, but you can still setup your own scenes/sources as well.

![image](https://github.com/user-attachments/assets/36615451-13e6-4b82-b063-cf2ece4e0793)

- **1** - Game/Window to capture
- **2a** - Window Capture works on most applications.
- **2b** - Game Capture for if your Game is fullscreen, or if Window Capture does not work.


## GSM Config

To open the configuration GUI:

Right-click on the tray icon and click `Open Settings`

![image](https://github.com/user-attachments/assets/d0a033aa-e34f-48ed-9c5e-5c69cd43461a)

The GUI loads with default values for each setting, so if you’re just getting started, you may only need to change settings in the `anki` tab to match your note type. If you make changes, remember to click **Save Settings** to apply them.
Please take a second to look through the config to see what is available, there is a lot of extra functionality hidden
behind config options.

### Websocket

GSM supports receiving text from either clipboard or websocket. I have websocket turned on by default to encourage its usage, since it's cleaner for the user.

![image](https://github.com/user-attachments/assets/9da7e562-56e7-4556-8778-a52f280f083b)

### Anki

These fields should correspond to whatever is in your Anki card. Sentence, Sentence Audio, Picture, and Word are all either required or highly encouraged.

![image](https://github.com/user-attachments/assets/72e4893b-cd8f-4a27-bdd5-ff41ce38a187)

### Paths

* **Folder to Watch**: This needs to be the same as what was set in OBS. GSM uses this directory to watch for any new audio/picture created by the OBS replay buffer so that it can process these files and send them to Anki. It can be left as default, but if you do decide to change it, make sure your Recording Path in OBS setting matches your new watch directory.

### Audio Fine-Tuning

There are a few settings that give you the power to adjust the end audio result.

* Audio -> **Beginning Offset**: This adds time to the beginning of the audio trim and it should almost always be negative.
* Audio -> **End Offset**: This adds time to the RESULT of the Voice Activation Trim. I doubt you will ever need to change this. It's just there so you can catch any leftover voice inflections at the end of the voiceline.
* VAD -> **Trim Beginning**: This allows the result of the Voice Activation to trim the beginning of the audio. Useful if you need a large negative offset, and there is a lot of empty space before your voicelines.
* Audio -> **External Audio Editing Tool**: This will allow you to open the audio in Anki with an external tool to do editing post creation. I recommend [ocenaudio](https://www.ocenaudio.com/), and have a [video](https://www.youtube.com/watch?v=LKFQFy2Qm64) demoing its usage.

![image](https://github.com/user-attachments/assets/2b39a7fa-99e3-4d9a-b040-0453ff88a6ab)

Here are some extra images of the configuration window.

![image](https://github.com/user-attachments/assets/ffac9888-de0a-412b-817f-e22a55ce7b55)![image](https://github.com/user-attachments/assets/981c112a-1ddc-4e07-9c39-57fe46644ff5)![image](https://github.com/user-attachments/assets/29470a97-6013-4ca8-9059-48af735eb3a8)![image](https://github.com/user-attachments/assets/8e9c8f03-dc43-4822-a3c5-43f36ca65364)


# How to Uninstall GSM

There are shortcuts taken in the GSM installation and setup that I haven't figured out how to clean up yet.

To fully uninstall GSM you will need to.

1. Uninstall GSM in Windows
2. Remove the `C:\Users\{YOUR_USER}\AppData\Roaming\GameSentenceMiner` if you want to remove everything.
3. If you want to keep settings, in the above folder remove `python`, `obs-studio`, `ffmpeg` to get most of the files. This will keep your config in case you want to install GSM at a later date.
4. If you run into issues removing the whole folder, make sure you don't have GSM open, Gsm's OBS open, GSM's OcenAudio open, etc.


