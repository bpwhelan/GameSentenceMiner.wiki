This page tries to provide some resources for troubleshooting GSM when it is not working properly. I will put this in a bit of an FAQ style.

# Setup/Use

### Says "Replay Buffer Saved" but does nothing else

GSM is not aware of the path that OBS is saving files to. These both need to be the same in order for GSM to pick up the replay.

![image](https://github.com/user-attachments/assets/3c3fb851-0dba-45b2-8687-bca4546d73ff)
![image](https://github.com/user-attachments/assets/70c1333f-fd34-418d-b03a-53d63d19e2d6)

### I don't want to use 1-click creation, how do I use GSM?

This is actually how it used to be in the first iteration of GSM. All you will need to do is save the replay buffer in OBS, and GSM will kick it's processing off and update the latest card in Anki. You can configure hotkey in OBS's settings.

# Audio

The Audio Trimming Logic has not been touched for months, and I don't plan on making changes anytime soon. With that being said, here are some issues you may face.

### There is a bunch of Extra Audio at the beginning of my card. 

It's likely that GSM is not receiving Texthook/Clipboard Events from your texthooking software. Double check these settings in GSM and your texthooker to make sure they line up.

### Audio is cut off in the beginning

There isn't really much I can do about this. It's likely due to a poorly timed hook. What you can do however is set a negative `beginning offset` in GSM's `Audio` Settings. Note that `End Offset` also exists.

This could also be due to using a feature like Agent's "Translate", which creates a 2nd text event, and breaks the timing.

# OBS

### The Screenshot looks bad or has weird resolution/format

My script simply takes what is displayed in the OBS replay buffer at a certain point in time, so look through the OBS settings in order to attempt to fix any issues you have with screenshots.

### OBS Settings aren't saving after I close GSM

This is something I can't fix, since OBS doesn't have a way to externally close gracefully. I prefer this due to pure convenience. Try closing OBS before GSM if you find that your changes in OBS aren't sticking. 

# Misc

### GSM is making changes to cards I made from other sources (i.e. Anime)

There is an option to only work on Anki Cards that have a certain tag, this, in collaboration with `Profiles` in Yomitan can help alleviate this. I won't explain here, but I'm sure you can find some resources on how to setup profiles in Yomitan.