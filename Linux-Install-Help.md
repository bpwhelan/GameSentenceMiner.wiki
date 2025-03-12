Linux is technically supported, but is not the main focus of this project. I like Linux Gaming as a concept, but Windows will likely always be king in that regard. These instructions are very rough, but were done on a fresh install of Ubuntu.

IF you want to do this for Steam Deck, and have a Windows Machine, I would personally recommend instead having a setup that includes Installing GSM/Anki on Windows, and then remote gaming with Moonlight/Sunshine. You can map the back buttons to alt tab, etc, and the little square areas for mouse interaction. I might write more detialed instructions at another time.

Instructions for debian/ubuntu, I will not make instructions for other distros, linux people are responsible for figuring it out beyond that.

Install Python and other  sudo apt install python3 python3-venv python3-tk python3-pip
Make new venv `python3 -m venv venv` (maybe do this in ~/.config/GameSentenceMiner for cleanliness, but up to you)
activate: `source venv/bin/activate`
install gsm `pip install gamesentenceminer`
Install obs

## Configure OBS:
* Tools -> Websocket Server -> Turn on Websocket Server, Get password and put it in GSM's config OR turn off auth (should be fine for private network)
    * Settings -> Output
        * Recording
            * Recording Path: Set to /home/{YOUR_USER}/Videos/GSM
            * Recording Quality: High Quality (Optional
            * Audio Encoder: Opus (Optional)
        * Replay Buffer
        * Maximum Replay Time 60-90s
    * Setup Scene for your game, I cant really help with this, just make sure you get audio and video output


***


Install Anki and Anki Connect (assume this is already done)

run `gamesentenceminer` in terminal that's venv activated

I do not have a viable gaming setup, so I cannot really test mining from a game currently, but I know at least one person has had success with it in linux.

Known Issues just from me looking around…

Tray icon Doesn’t work, you need to manually run `python -m GameSentenceMiner.config_gui` while venv activated, or edit the config manually at `~/.config/GameSentenceMiner/config.json`

```python
root = ttk.Window(themename='darkly')
window = ConfigApp(root)
```