# Install

Grab the latest Installer `https://github.com/bpwhelan/GameSentenceMiner/releases` and run it. 

It will install everything for you, including:

- Python
- GameSentenceMiner Python Package and it's dependencies
- OBS
- FFmpeg

It will also do some basic config setup for you in both OBS and GSM, but there are a few settings I want to also explain in the next section.

# Setup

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

Here is an example of setting up a source for a game.

![image](https://github.com/user-attachments/assets/bd1b39f9-b1b6-4722-895b-d457570b503e)
![image](https://github.com/user-attachments/assets/7941d90d-2fd7-49e6-bc29-c29189e93051)


## GameSentenceMiner

To open the configuration GUI:

Right-click on the tray icon and click `Open Settings`

![image](https://github.com/user-attachments/assets/d0a033aa-e34f-48ed-9c5e-5c69cd43461a)

The GUI loads with default values for each setting, so if you’re just getting started, you may only need to change settings in the `anki` tab to match your note type. If you make changes, remember to click **Save Settings** to apply them.
Please take a second to look through the config to see what is available, there is a lot of extra functionality hidden
behind config options.

### Websocket

GSM supports receiving text from either clipboard or websocket. I have websocket turned on by default to encourage its usage, since it's cleaner for the user; however, if you need to use clipboard for programs like OCR/Kamui, you need to turn this OFF.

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



