# Reason

OBS has more than a decade of commit history related to fixing issues with capturing gameplay that OwOCR or any other python project simply cannot keep up with. If there are issues that you find with screen capture targeting the window, I highly recommend trying this alternative workflow out.

Some potential known issues that this might fix.

- Game Flickering
- Game Window Title changing and breaking OCR
- Game Scaling/Magpie causing issues

# Solution: OBS Source Projector

Instead of targeting the game's window, you can open up the OBS projector (either from the preview, or the source) and target it instead for OCR. Just make sure that the OBS Projector is NOT minimized. It can be in the background, but if it's minimized, GSM's OCR will not work. 

Also make sure you draw any areas on the OBS Projector, not the game.

## 1. Open Projector

Here are multiple ways you can open the projector, you only need to do one. Both Windowed and FullScreen do work, but I would recommend fullscreen especially if you want to OCR the entire window.

![image](https://github.com/user-attachments/assets/7f30e34b-da49-4e59-9e28-d7ecaad3b44a)
![image](https://github.com/user-attachments/assets/b9202b1a-ae63-40b3-a2d8-2588cb9dc3a8)
![image](https://github.com/user-attachments/assets/dce93d79-bafc-4010-ac19-5cf46baebf4f)

## 2. Target Projector
![image](https://github.com/user-attachments/assets/7fef63af-ac41-4a2a-9d79-f1360db34818)

## 3. Draw Box on Projector
![image](https://github.com/user-attachments/assets/68ab6118-ad25-4eef-b2a2-2557bc299c3a)

## 4. Run OCR

That should be it! Now just run OCR and it will take screenshots of the projector for OCR instead of your game.

