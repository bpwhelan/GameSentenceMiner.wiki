Of course. Here is a detailed raw markdown wiki page based on the provided Python code. It elaborates on each setting, explains the significance of the color-coded options, and includes placeholders for images.

---

# GameSentenceMiner Configuration Guide

Welcome to the comprehensive guide for configuring GameSentenceMiner (GSM). This document details every setting available in the configuration window to help you tailor the application to your specific sentence mining workflow.

## Legend for Settings

Throughout the configuration window, you'll notice that some setting labels are color-coded. Here's what they mean:

-   <span style="color:darkorange">**Orange Text**</span>: **Important / Required Setting**. These settings are crucial for the core functionality of GSM. Incorrect or missing values for these settings will likely cause the application to fail or not work as expected.
-   <span style="color:red">**Red Text**</span>: **Advanced / Potentially Risky Setting**. These are advanced options that can significantly alter behavior. They may have unintended side effects or require a deeper understanding of the underlying tools (like FFmpeg). Use them with caution.
-   <span style="color:green">**Green Text**</span>: **Recommended / Quality-of-Life Setting**. These settings are optional but highly recommended for a better, more organized, or more efficient user experience.

---

## Table of Contents

1.  [General Tab](#general-tab)
2.  [Paths Tab](#paths-tab)
3.  [Anki Tab](#anki-tab)
4.  [VAD (Voice Activity Detection) Tab](#vad-voice-activity-detection-tab)
5.  [Features Tab](#features-tab)
6.  [Screenshot Tab](#screenshot-tab)
7.  [Audio Tab](#audio-tab)
8.  [OBS Tab](#obs-tab)
9.  [Profiles Tab](#profiles-tab)
10. [AI Tab](#ai-tab)
11. [Advanced Tab](#advanced-tab)

---

## General Tab

This tab contains the most fundamental settings for how GSM receives input and general application behavior.



### <span style="color:darkorange">Websocket Enabled</span>

> **Tooltip**: Enable or disable WebSocket communication. Enabling this will disable the clipboard monitor.

**Details**: This is one of the two primary methods for getting text into GSM. When enabled, GSM opens a WebSocket server that can receive text from other applications, most commonly a browser-based texthooker like the one built into GSM or an external one. This method is generally faster and more reliable than clipboard monitoring, as it's a direct connection.

**Recommendation**: This is the **recommended** method for input. If you are using a texthooker that supports WebSockets, you should enable this.

### <span style="color:darkorange">Clipboard Enabled</span>

> **Tooltip**: Enable or disable Clipboard monitoring.

**Details**: This is the second primary method for getting text into GSM. When enabled, GSM will constantly monitor your system's clipboard. Any time new text is copied (e.g., from a game, a visual novel, or a web page), GSM will process it as a new line.

**Recommendation**: Use this if your texthooking method doesn't support WebSockets, or if you are mining from sources where you can only copy text. It's a reliable fallback but can be accidentally triggered by copying other things.

### <span style="color:red">Allow Both Simultaneously</span>

> **Tooltip**: Enable to allow GSM to accept both clipboard and websocket input at the same time.

**Details**: This advanced setting allows both the WebSocket server and the clipboard monitor to be active at once. This means GSM will process text it receives from *either* source.

**Warning**: This can lead to confusion or duplicate entries if you are not careful. For example, if your texthooker sends text via WebSocket and *also* copies it to the clipboard, GSM might process the line twice. Only enable this if you have a specific workflow that requires input from two different sources simultaneously.

### Websocket URI(s)

> **Tooltip**: WebSocket URI for connecting. Allows Comma Separated Values for Connecting Multiple.

**Details**: This specifies the address and port for the WebSocket server(s) that GSM will listen to. The default is `ws://localhost:55000`. If you need to listen to multiple sources (e.g., a texthooker and an OCR tool), you can provide a comma-separated list like `ws://localhost:55000,ws://localhost:55003`.

### Texthook Replacement Regex

> **Tooltip**: Regex to run replacement on texthook input, set this to the same as what you may have in your texthook page.

**Details**: Some texthookers add extra characters or artifacts to the text they extract (e.g., control codes, speaker names). This field allows you to specify a Regular Expression (Regex) to automatically clean up the incoming text before GSM processes it. This should mirror any replacement rules you have set up in your texthooker page.

### Open Config on Startup

> **Tooltip**: Whether to open config when the script starts.

**Details**: A simple convenience setting. If checked, this configuration window will automatically appear every time you launch GameSentenceMiner.

### Open GSM Texthooker on Startup

> **Tooltip**: Whether to open Texthooking page when the script starts.

**Details**: If checked, your default web browser will automatically open the built-in GSM texthooker page on startup. This is useful if it's the primary part of your workflow.

### GSM Texthooker Port

> **Tooltip**: Port for the Texthooker to run on. Only change if you know what you are doing.

**Details**: Specifies the network port for the built-in texthooker web page. The default is `8001`. You should only change this if the default port is already in use by another application on your system.

---

## Paths Tab

This tab is for configuring all the essential file and folder locations that GSM reads from and writes to.



### <span style="color:darkorange">Folder to Watch</span>

> **Tooltip**: Path where the OBS Replays will be saved.

**Details**: This is arguably the most critical path setting. It **must** point to the exact same directory where OBS is configured to save its Replay Buffer files. GSM monitors this folder for new video files. If this is incorrect, GSM will never find any replays to process.

**How to find in OBS**: Go to `OBS > Settings > Output > Recording` and find the `Recording Path`. Then, go to the `Replay Buffer` tab and ensure `Enable Replay Buffer` is checked.



### <span style="color:darkorange">Audio Destination</span>

> **Tooltip**: Path where the cut Audio will be saved.

**Details**: This is the folder where the final, trimmed audio clips will be saved. It is highly recommended to set this to your Anki `collection.media` folder so that Anki can find the audio files automatically.

**Recommendation**: Set this to `%APPDATA%\Anki2\[Your Anki Profile Name]\collection.media` on Windows.

### <span style="color:darkorange">Screenshot Destination</span>

> **Tooltip**: Path where the Screenshot will be saved.

**Details**: Similar to the Audio Destination, this is where the final screenshot images will be saved. This should also be set to your Anki `collection.media` folder.

### Remove Video

> **Tooltip**: Remove video from the output.

**Details**: If enabled, GSM will delete the original OBS replay video file after it has successfully processed it and extracted the audio and/or screenshot. This is useful for saving disk space.

### Remove Audio

> **Tooltip**: Remove audio from the output.

**Details**: If enabled, the temporary, untrimmed audio file created during processing will be deleted. This is generally recommended to keep your processing folders clean.

### Remove Screenshot

> **Tooltip**: Remove screenshots after processing.

**Details**: If enabled, GSM will delete the intermediate screenshot file after it's been moved to the final destination and added to Anki.

---

## Anki Tab

This tab controls all interactions with Anki, including which fields to update and how to tag your cards.



### Update Anki

> **Tooltip**: Automatically update Anki with new data.

**Details**: This is the master switch for all Anki integration. If this is disabled, GSM will still process video and create audio/screenshots, but it will not attempt to connect to Anki or update any cards.

### <span style="color:darkorange">Anki URL</span>

> **Tooltip**: The URL to connect to your Anki instance.

**Details**: This is the address for the AnkiConnect add-on, which allows GSM to communicate with Anki. The default `http://localhost:8765` should work for most users. You must have the AnkiConnect add-on installed in Anki for this to work.

### <span style="color:darkorange">Field Mappings (Sentence, Sentence Audio, Picture, Word, etc.)</span>

> **Tooltips**: Field in Anki for...

**Details**: These fields are the core of the Anki integration. You must enter the **exact names** of the fields from your Anki Note Type that you want GSM to populate.

-   **Sentence Field**: The field where the dialogue text will go.
-   **Sentence Audio Field**: The field for the audio clip.
-   **Picture Field**: The field for the screenshot.
-   **Word Field**: The field for the target word (used in Full Auto mode).
-   **Previous Sentence/Image Field**: Optional fields to store the context from the previous line of dialogue.

**CRITICAL**: If the names here do not match your Anki Note Type *exactly* (including capitalization and spacing), the update will fail.



### Add Tags

> **Tooltip**: Comma-separated custom tags for the Anki cards.

**Details**: Any tags you list here (separated by commas) will be added to every Anki card that GSM creates or updates. Example: `MyGame, SentenceMining, Unsorted`.

### <span style="color:green">Tags to work on</span>

> **Tooltip**: Comma-separated Tags, script will only do 1-click on cards with these tags (Recommend keep empty, or use Yomitan Profile to add custom tag from texthooker page)

**Details**: This setting acts as a filter. It's primarily used with "Full Auto Mode".
-   If **empty** (recommended for most), GSM will add audio/screenshots to the most recently created Anki card.
-   If **filled** (e.g., with `gsm-mine`), GSM will *only* operate on cards that already have this specific tag. This is an advanced workflow where you might use a tool like Yomitan to create a basic card with the `gsm-mine` tag, and then GSM later finds that card to add the media.

### <span style="color:green">Add Game as Tag</span> & <span style="color:green">Game Parent Tag</span>

> **Tooltip (Add Game as Tag)**: Include a tag for the game on the Anki card.
> **Tooltip (Parent Tag)**: Parent tag for the Game Tag. If empty, no parent tag will be added. i.e. Game::{Game_Title}. You can think of this as a "Folder" for your tags.

**Details**: These two settings work together to automatically organize your Anki cards by game. The "Current Game" is determined by your active profile name or OBS scene.
-   **Example**: If `Parent Tag` is `Games` and the current game is `FinalFantasyX`, the resulting Anki tag will be `Games::FinalFantasyX`. This creates a nested tag structure in Anki, which is excellent for organization.

### Overwrite Audio / Overwrite Picture

> **Tooltip**: Overwrite existing audio/pictures in Anki cards.

**Details**: If enabled, GSM will replace any existing content in the audio or picture fields of an Anki card. If disabled, it will not add the new media if the field is already filled.

### Multi-line Mining Overwrite Sentence

> **Tooltip**: When using Multi-line Mining, overwrite the sentence with a concatenation of the lines selected.

**Details**: When using the multi-line mining feature in the texthooker, this setting controls what happens to the sentence field. If enabled, the selected lines are joined together (using the line-break character from the Advanced tab) and overwrite the content of the `Sentence Field` in Anki.

---

## VAD (Voice Activity Detection) Tab

This tab contains settings for automatically trimming audio clips to isolate only the spoken dialogue, cutting out silence or background noise.



### Voice Detection Postprocessing

> **Tooltip**: Enable post-processing of audio to trim just the voiceline.

**Details**: This is the master switch for the VAD features. If disabled, GSM will simply take a raw audio slice based on the offsets in the Audio tab. If enabled, it will use the models and settings on this tab to intelligently find and trim the audio.

### <span style="color:darkorange">Select VAD Model</span>

> **Tooltip**: Select which VAD model to use.

**Details**: This is the primary engine for voice detection.
-   **whisper**: Uses OpenAI's Whisper model locally. Very accurate but can be slow depending on the model size selected below.
-   **silero**: A faster, lightweight local model. Good for speed, may be less accurate than Whisper.
-   **vosk**: Another local model, similar in performance to Silero.
-   **groq**: A cloud-based model that is extremely fast. Requires an API key (configured in the AI tab).

### Backup VAD Model

> **Tooltip**: Select which model to use as a backup if no audio is found.

**Details**: If the primary VAD model fails to find any speech in the audio clip, GSM can optionally try again with a backup model. This is useful if you want to use a fast primary model (like Silero) and fall back to a more robust one (like Whisper) only when needed. Setting it to `OFF` disables this feature.

### <span style="color:darkorange">Audio End Offset</span>

> **Tooltip**: Offset in seconds from end of the video to extract.

**Details**: This setting (mirrored from the Audio tab for convenience) defines the length of the **initial audio clip** that is fed into the VAD model. It's a critical tuning parameter.
-   **If too short**: The actual voice line might be cut off before the VAD even gets to process it.
-   **If too long**: VAD processing will take longer.
-   You need to find a "goldilocks" value for the game you're playing, typically a few seconds longer than the longest expected voice line. For example, if most lines are 3-5 seconds, a value of `7` or `8` is a safe bet.

### Trim Beginning / Beginning Offset

> **Tooltip**: Beginning offset after VAD Trim, Only active if "Trim Beginning" is ON. Negative values = more time at the beginning.

**Details**: After VAD finds the start of the speech, these settings let you fine-tune it.
-   **Trim Beginning (Checkbox)**: Enables/disables this feature.
-   **Beginning Offset (Value)**: Adds or removes a small amount of time from the beginning of the VAD-trimmed clip. A small negative value (e.g., `-0.1`) is often useful to ensure the very beginning of the sound isn't clipped.

### Cut and Splice Segments / Padding

> **Tooltip**: Cut Detected Voice Segments and Paste them back together. More Padding = More Space between voicelines.

**Details**: This is a powerful but advanced feature for handling audio clips with multiple, separate voice lines (e.g., a character speaks, pauses, then speaks again).
-   When enabled, VAD will find all distinct speech segments.
-   It will then cut them out and stitch them together into a single audio file.
-   **Padding**: This value (in seconds) determines the length of the silence inserted between the stitched segments.

---

## Features Tab

This tab controls various automated behaviors and quality-of-life features.



### Full Auto Mode

> **Tooltip**: Yomitan 1-click anki card creation.

**Details**: This enables the "one-click" workflow. In this mode, GSM listens for new card creations in Anki (specifically, from a tool like Yomitan). When it detects a new card, it automatically grabs the most recent OBS replay and adds the corresponding audio and screenshot to that new card.

### Notify on Update

> **Tooltip**: Notify the user when an update occurs.

**Details**: If enabled, GSM will show a system notification (a small pop-up in the corner of your screen) whenever it successfully updates an Anki card.

### Open Anki Edit / Open Anki Note in Browser

> **Tooltip**: Automatically open Anki for editing after updating. / Open Anki note in browser after updating.

**Details**: These settings provide immediate feedback. After updating a card, GSM can either open the Anki card editor window directly or open the Anki browser focused on the card that was just updated.

### Backfill Audio

> **Tooltip**: Fill in audio data for existing entries.

**Details**: This is a special mode for a niche workflow. Instead of creating new cards, it's used to add audio/screenshots to *existing* cards. When you trigger a mine (e.g., via clipboard), GSM will search for an Anki card with that exact sentence and add the media to it. **Warning**: This cannot be used at the same time as Full Auto Mode.

---

## Screenshot Tab

This tab controls everything related to capturing, processing, and timing screenshots.



### Enabled

> **Tooltip**: Enable or disable screenshot processing.

**Details**: The master switch for all screenshot functionality. If disabled, no screenshots will be taken or processed.

### Width, Height, Quality, Extension

> **Tooltip**: Width/Height/Quality/Extension of the screenshot.

**Details**: These settings control the final output of the image.
-   **Width/Height**: The dimensions to resize the screenshot to.
-   **Quality**: For lossy formats like `jpeg` and `webp`, this controls the compression level (0-100).
-   **Extension**: The file format. `webp` or `avif` are recommended for a good balance of quality and small file size.

### <span style="color:red">FFmpeg Reencode Options</span>

> **Tooltip**: Custom FFmpeg options for re-encoding screenshots.

**Details**: For advanced users who want full control over image processing. This field allows you to provide your own custom FFmpeg command-line arguments for converting the raw screenshot to the final format. This overrides the basic width/height/quality settings.

### Screenshot Timing & <span style="color:darkorange">Screenshot Offset</span>

> **Tooltip (Timing)**: Select when to take the screenshot relative to the line: beginning, middle, or end.
> **Tooltip (Offset)**: Time in seconds to offset the screenshot based on the Timing setting above.

**Details**: These two settings are crucial for getting the perfect screenshot. The final screenshot time is calculated as:
`Timestamp of the line + Position_Based_Time + Offset`
-   **Timing**: Determines the base point. `beginning` is the timestamp of the line, `end` is the timestamp + the VAD-trimmed audio duration, and `middle` is the timestamp + half the audio duration.
-   **Offset**: A positive or negative value in seconds to further adjust the timing.
-   **Example**: To take a screenshot 0.5 seconds *after* a voice line finishes, you would set Timing to `end` and Offset to `0.5`.

---

## Audio Tab

This tab controls the specifics of audio extraction and processing.



### Enabled

> **Tooltip**: Enable or disable audio processing.

**Details**: The master switch for all audio functionality. If disabled, no audio will be extracted or processed.

### <span style="color:darkorange">Audio Extraction Beginning Offset</span>

> **Tooltip**: Offset in seconds from beginning of the video to extract (Should Usually be negative or 0).

**Details**: This setting adjusts the start time of the initial audio clip relative to the timestamp of the dialogue line. Since the replay buffer captures video *before* you press the hotkey, this value is almost always **negative**. It represents how much time *before* the line was registered should be included in the initial audio slice. Finding the right value (e.g., `-1.5`) is key to ensuring the beginning of the voice line is captured.

### <span style="color:red">Audio Extraction End Offset</span>

> **Tooltip**: Offset in seconds to trim from the end before VAD processing starts. Warning: May Result in lost audio if negative.

**Details**: This is an advanced tuning parameter. It shortens the initial audio clip *from the end* before it's sent to the VAD. For example, if your initial clip is 10s long and this is set to `2`, the VAD will only process the first 8s. This can be useful for cutting out trailing game sounds but is dangerous as it can also cut off the voice line itself. Use with caution.

### <span style="color:red">FFmpeg Reencode Options</span> & FFmpeg Preset Options

> **Tooltip**: Custom FFmpeg options for re-encoding audio files. / Select a preset FFmpeg option...

**Details**: These options control how the final audio clip is encoded.
-   **Preset Options**: Provides a dropdown of common, tested FFmpeg commands for tasks like normalizing volume (`loudnorm`), fading in to prevent clipping, and converting to mono. This is the recommended way to set these options.
-   **Reencode Options**: If you select "Custom" from the preset dropdown, you can write your own FFmpeg command here for full control.

### <span style="color:green">External Audio Editing Tool</span>

> **Tooltip**: Path to External tool that opens the audio up for manual trimming. I recommend OcenAudio for in-place Editing.

**Details**: This allows you to integrate a third-party audio editor into your workflow. If `Enabled` is checked, after GSM performs its automatic trimming, it will open the resulting audio file in the specified program (e.g., Audacity, OcenAudio). This gives you a chance to manually review and perfect the trim before it's saved to Anki. OcenAudio is particularly recommended because it can save over the original file directly.

---

## OBS Tab

This tab controls the integration with OBS (Open Broadcaster Software).



### Enabled, Host, Port, Password

> **Tooltip**: Standard OBS WebSocket connection settings.

**Details**: These settings are for connecting to the OBS WebSocket plugin, which allows GSM to control OBS (like starting/stopping the replay buffer) and get information (like the current scene). You must have the OBS WebSocket plugin enabled in OBS (`Tools > WebSocket Server Settings`). The values here must match your OBS configuration.

### Get Game From Scene Name

> **Tooltip**: Changes Current Game to Scene Name.

**Details**: A very useful automation feature. If enabled, whenever you switch scenes in OBS, GSM will check if you have a Profile with a name that matches the new scene. If it finds one, it will automatically switch to that profile. This lets you have different settings for different games and switch between them seamlessly just by changing your OBS scene.

---

## Profiles Tab

This tab allows you to manage multiple configurations for different games or use cases.



### Select Profile

> **Tooltip**: Select a profile to load its settings.

**Details**: The dropdown shows all your saved profiles. Selecting a profile immediately loads all its associated settings across all tabs. The `Default` profile cannot be deleted.

### Add / Copy / Delete Profile

> **Tooltip**: Standard profile management buttons.

**Details**:
-   **Add Profile**: Creates a new, blank profile based on the default settings.
-   **Copy Profile**: Creates a duplicate of the currently selected profile, which is useful for making small tweaks for a new game.
-   **Delete Profile**: Deletes the currently selected profile (except for `Default`).

### OBS Scene (Auto Switch Profile)

> **Tooltip**: Select an OBS scene to associate with this profile. (Optional)

**Details**: This is the other half of the "Get Game From Scene Name" feature. Here, you can link one or more OBS scenes to the current profile. When OBS switches to any of the selected scenes, GSM will automatically activate this profile. You can select multiple scenes by holding `Ctrl` or `Shift` while clicking.

---

## AI Tab

This tab configures generative AI features, such as automatic translations or context generation.



### Enabled

> **Tooltip**: Enable or disable AI integration.

**Details**: Master switch for AI features. Requires an internet connection and a valid API key for the selected provider.

### Provider, Model, and API Key

> **Tooltip**: Select the AI provider and model, and enter your API key.

**Details**: Choose your AI service (e.g., Gemini, Groq), the specific model you want to use, and enter your secret API key. The key is stored locally in your configuration file.

### Anki Field

> **Tooltip**: Field in Anki for AI-generated content.

**Details**: The name of the Anki field where the output from the AI will be placed (e.g., a `Translation` or `Context` field).

### Use Canned... / Custom Prompt

> **Tooltip**: Use a pre-defined prompt or write your own.

**Details**: This controls the instructions given to the AI.
-   **Canned Prompts**: GSM provides built-in prompts for common tasks like translation or explaining context.
-   **Custom Prompt**: You can write your own prompt for more advanced or specific tasks. The text from the sentence will be appended to your custom prompt.

---

## Advanced Tab

This tab contains miscellaneous settings for advanced users or niche workflows.



### Audio Player Path / Video Player Path

> **Tooltip**: Path to the audio/video player executable.

**Details**: This allows you to specify a media player (like MPC-HC or VLC) to quickly preview your content. Using the "Play Latest Audio" hotkey will open the most recently mined clip in the specified player. The video player option will even seek to the correct timestamp in the original replay file.

### Play Latest Video/Audio Hotkey

> **Tooltip**: Hotkey to trim and play the latest audio.

**Details**: The keyboard shortcut that triggers the audio/video preview feature described above.

### Multi-line... Settings

> **Tooltip**: Settings for multi-line mining.

**Details**: These control the behavior of the multi-line mining feature in the texthooker.
-   **Line-Break**: The character(s) to insert between joined sentences (e.g., `<br>` for an HTML line break in Anki).
-   **Sentence Storage Field**: A temporary field in Anki to hold the combined text.

### Polling Rate

> **Tooltip**: Rate at which Anki will check for updates (in milliseconds).

**Details**: When in "Full Auto Mode," this determines how frequently GSM asks Anki if a new card has been created. A lower value means faster response but higher resource usage. The default is usually fine.