# GSM Overlay
<img alt="image" src="https://github.com/user-attachments/assets/9b3a4139-1e39-4a1c-9ffe-b661925787e9" />

GSM Overlay is a separate app that is packaged in with GSM on Windows. This app allows for Yomitan lookups directly on the page where the text is in the game. All that's really needed to get this working is booting it up from GSM's `Home` Tab, and setting up Yomitan or importing Yomitan Settings/Dictionaries.

## Hotkeys

These are currently hard-coded but may be customizable in the future.

* **`Alt + Shift + H`** - Hide/Show Main Box
* **`Alt + Shift + J`** - Hide/Show Overlay - Useful if you cant seem to click on something because the overlay is in the way.
* **`Alt + Shift + Y`** - Open Yomitan Settings


# Floating Box

<img alt="image" src="https://github.com/user-attachments/assets/e7b50742-8d43-44d6-b08d-924d057a177b" />

This is just an alternative to the on-screen lookups, and exists so you can get into Settings/Yomitan Settings. This can be hidden using `Alt+Shift+H` to just use the on-screen lookups.


## Settings

<img alt="image" src="https://github.com/user-attachments/assets/328b8e69-fca0-490a-958b-1279302a4f41" />

* **Font Size** - Change the font size of the text in the main box.
* **Primary Websocket URI** - This is the URI that receives plaintext that goes into the mainbox. <span style="color:red">This should not be changed unless you know what you're doing.</span>
* **Secondary Websocket URI** - This is the URI that receives Character-Level Coordinates for on-screen lookups. <span style="color:red">This should not be changed unless you know what you're doing.</span>
* **Enable Magpie Compatibility** - If you use Magpie, enabling this will allow GSM Overlay to work with Magpie Scaled Windows. This changes a lot of functionality in the overlay, so only enable this if you use Magpie, or want this overlay to be more greedy with focus.

## Recommended Yomitan Settings

These are just settings I like to use with GSM Overlay to give a true overlay experience, these are completely optional.

* Scanning -> Scan modifier key - `No key` - Just hover over text to scan.
* Scanning -> Select Matched Text - `Disabled` - Looks nice.
* Pop up Behavior -> Auto-hide search popup - `Enabled` - Delay - `50` - Hides the popup after a short delay if you move your mouse away.
