Since GSM relies on Text Events from voicelines, it helps if the text event is tight to the beginning of the voice line, which is often the case when using some tools that hook into the game and pipe text to clipboard/websocket like Agent/Textractor.

However, this is not the case with some OCR systems, such as Kamui. Something triggers the OCR to read the current frame, and then that text may get sent to clipboard. The timing is not as consistent as a texthook, but there are some things in GSM that can help.

Note: Make sure you have **Websocket** turned **OFF** in GSM settings to allow it to listen to clipboard if using Kamui. And Make sure "Copy To Clipboard" Is Enabled in Kamui.

![python_sjUHa3enQc](https://github.com/user-attachments/assets/8190889e-f255-496c-8af9-c95a3ac522dc)

![image](https://github.com/user-attachments/assets/35f0426e-9f62-459d-9279-282171b5eb78)


## Beginning Offset

This setting allows you to add extra space at the beginning of the audio to account for any delay in receiving the text event. you almost always want this to be negative. If the voice in your cards always starts in the middle of the line, add more delay. Also try to scan as soon as the text appears if you can.

![image](https://github.com/user-attachments/assets/78b3d699-871e-4aa1-8047-5a79e3b4e3cf)


## VAD-Trim Beginning

This setting allows the result from Voice Activation to trim the beginning of the audio, this setting is off by default, but could help in the case where you need a large beginning offset.

![image](https://github.com/user-attachments/assets/83ae188f-78c3-4823-9713-75b3fabe4f08)

## Open in External Program

This is a workflow that can help with fine tuning the resulting audio, I recommend using [ocenaudio](https://www.ocenaudio.com/) for this. I have a video out explaining and demoing this feature [here](https://www.youtube.com/watch?v=LKFQFy2Qm64)

![image](https://github.com/user-attachments/assets/9196fe48-c0dd-4e28-bdd0-93d856b21b81)
