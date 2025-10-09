<img alt="image" src="https://github.com/user-attachments/assets/2806a3cb-2cb4-4a2a-a419-c7ae71fde16f" />

In GSM's OCR, there are multiple boxes available for selection. Each box serves a specific purpose:

1. <span style="color:green"><strong>Green Box</strong></span> - **Left Click**: This is the primary selection box. It is used for dialogue or any text that should be captured automatically.

2. <span style="color:orange"><strong>Orange Box</strong></span> - **Shift + Left Click**: This box designates areas that should be ignored during the OCR process. Any text within this box will not be captured at all.

3. <span style="color:purple"><strong>Purple Box</strong></span> - **Ctrl + Left Click**: This box should be used for menus or any text that should not be captured automatically. You can capture the text in this area using the `Manual/Menu OCR Hotkey`. This box also serves another purpose if it intersects with the green box that you can see an example of later in this document.

There are no technical limits to how many of each box you can have, but it is recommended to keep it to a minimum for ease of use and performance.

These boxes are not shown on your game, only in the area selector popup. You need a valid OBS Scene (setup in `Home`) in order to setup OCR for that game.


***


### Menu Boxes - Ignore Text from menus when captured automatically

In the case that ALL text that's captured automatically is in a purple box, the text will be ignored. This is useful for scenarios where you want to ensure that no text is captured automatically, such as when a menu is open. This is a good example here, when you open menu, this text will not be sent to texthooker. Note: Currently this is only for OneOCR as `Stability OCR`.

<img alt="image" src="https://github.com/user-attachments/assets/aaefe5e6-4a76-47f4-8fd9-f76883832299" />


## Import/Export Boxes

You can now import and export your configured boxes. This is useful for sharing your configuration with others or for backing up your configuration. This exports/imports to and from your **clipboard**. This is especially useful for if you have a complex setup and want to share it with others who want to play the same game.

![alt text](image.png)


***
