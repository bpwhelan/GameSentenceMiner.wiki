# GSM Overlay
<img alt="image" src="https://github.com/user-attachments/assets/9b3a4139-1e39-4a1c-9ffe-b661925787e9" />

GSM Overlay is a separate app that is packaged in with GSM on Windows. This app allows for Yomitan lookups directly on the page where the text is in the game. All that's really needed to get this working is booting it up from GSM's `Home` Tab, and setting up Yomitan or importing Yomitan Settings/Dictionaries.

# How does it work?

GSM Overlay works by creating a transparent window that sits on top of your game. When the window is open, GSM will then begin capturing your screen on every text event from Agent, Textractor, LunaTranslator, GSM's OCR, etc. And then scan that captured image for text. If text is found, it gets placed on-screen overtop of the text, but still invisible unless hovered.

## Hotkeys

These are currently hard-coded but may be customizable in the future.

* **`Alt + Shift + H`** - Hide/Show Main Box
* **`Alt + Shift + J`** - Hide/Show Overlay - Useful if you cant seem to click on something because the overlay is in the way.
* **`Alt + Shift + Y`** - Open Yomitan Settings
* **`Alt + Shift + S`** - Open Overlay's Settings


# Floating Box

<img alt="image" src="https://github.com/user-attachments/assets/e7b50742-8d43-44d6-b08d-924d057a177b" />

This is just an alternative to the on-screen lookups, and exists so you can get into Settings/Yomitan Settings. I recommend hiding this, and just relying on the on-screen lookups.


## Settings

### GSM Settings

These settings are located in GSM, not the Overlay.

![alt text](image-3.png)

* **Websocket Port** - Port the overlay listens on for incoming plaintext websocket messages <span style="color:red">You should pretty much never change this.</span> Default: `55499`.
* **Engine** - Which overlay engine to use (e.g. `lens`). Default: `lens`.
* **Monitor to Capture** - Monitor to capture for overlay.
* **Periodic Scan** - If enabled, the overlay will scan at regular intervals instead of only on text events. Default: `False`.
* **Periodic Interval** - Seconds between periodic scans when `periodic` is enabled. Default: `1.0`.
* **Scan Delay** - Seconds to wait after a text event before performing a scan (Useful if the game's text doesn't appear instantly). Default: `0.25`.
* **Periodic Match Ratio** - The minimum match ratio for detected text when using periodic scanning (0.0-1.0). Higher Value means more scans/updates. Default: `0.9`.
* **Local Scans Per Text Event** - Number of local OCR scans to perform per text event (0 = disabled). Default: `1`.
* **Minimum Character Size** - Ignore detected text smaller than this pixel height (set to `0` to disable). Default: `0`.

### Overlay Settings

These settings are located in the Overlay app itself. You can open the settings by pressing the `Alt + Shift + S` hotkey.

![alt text](image-1.png)

* **Font Size** - Change the font size of the text in the main box.
* **Primary Websocket URI** - This is the URI that receives plaintext that goes into the mainbox. <span style="color:red">This should not be changed unless you know what you're doing.</span>
* **Secondary Websocket URI** - This is the URI that receives Character-Level Coordinates for on-screen lookups. <span style="color:red">This should not be changed unless you know what you're doing.</span>
* **Enable Magpie Compatibility** - If you use Magpie, enabling this will allow GSM Overlay to work with Magpie Scaled Windows. This changes a lot of functionality in the overlay, so only enable this if you use Magpie, or want this overlay to be more greedy with focus.
* **Only show Overlay on Hotkey** - If enabled, the overlay window will only show and allow yomitan lookups when the `Show Overlay Hotkey` Hotkey is pressed. This is useful for games that have a lot of clickable elements that the overlay may get in the way of.
* **Show Background Behind Text** - If Enabled, a fading border will be placed around all text that's shown in the overlay.


## Recommended Yomitan Settings

These are just settings I like to use with GSM Overlay to give a true overlay experience, these are completely optional.

* Scanning -> Scan modifier key - `No key` - Just hover over text to scan.
* Scanning -> Select Matched Text - `Disabled` - Looks nice.
* Pop up Behavior -> Auto-hide search popup - `Enabled` - Delay - `50` - Hides the popup after a short delay if you move your mouse away.
* Pop up Behavior -> Allow scanning popup content - `Disabled` - Currently there is an issue with this enabled.

## Custom (Glassy) CSS for Yomitan
You can add this CSS to Yomitan's Custom CSS section to gives it the glassy look that fits better with the transparent overlay. This may be bundled into the overlay in the future.

### `Popup CSS`
```css
body {
  background: transparent !important; 
  color: #dfdfdf; /* default text color */
}

.gloss-sc-thead,
.gloss-sc-tfoot,
.gloss-sc-th {
  background-color: transparent;
}

.headword-term > ruby > rt {
  color: #979797;
}
```

### `Popup Outer CSS`

```css
/* This part goes in the "Popup outer CSS" */
/*========== Glassy efect ==========*/

iframe.yomitan-popup {
  background: rgba(45, 45, 55, 0.85) !important;
  backdrop-filter: blur(6px) !important;
  -webkit-backdrop-filter: blur(6px) !important;
  border-radius: 12px !important;
  border: 1px solid rgba(255, 255, 255, 0.2) !important;
}
```


## Known Issues/Troubleshooting

### Only the first part of the text is detected

This happens because the text appears slowly over time, and the overlay only captures the screen once per text event.

The preferred fix for this is setting your game to display text **instantly** if possible.

If your game does not support this, increase the `Scan Delay` setting in GSM Overlay Settings to a higher value (e.g. `0.5` or `1.0` seconds) so that it waits longer before capturing the screen. You can also use `Local Scans Per Text Event` to have it do multiple scans after a text event, to maintain snappiness.


### The yomitan popup is uninteractable

This is due to a bug with `Allow Scanning Popup Content` in Yomitan. The workaround is to disable that setting for now.

## Acknowledgements

* Original Project, pretty much entirely re-written though - https://github.com/Saplling/transparent-texthooker-overlay 
* Kalleo in TMW for inspiration for the CSS. [His Site](https://umnv.notion.site/Game-Resources-4e0d6ce2ff2842b682bfbfd68c8e2ea5). [Original Post](https://discord.com/channels/617136488840429598/778430038159655012/1399881302861152357)