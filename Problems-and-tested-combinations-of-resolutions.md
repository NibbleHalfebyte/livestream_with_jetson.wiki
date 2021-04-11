### Problems and tested combinations of resolutions

First, this is only important for people with different video sources and retro gaming consoles. This resolutions and settings are tested. If they don't work, check your configuration of the preset and if this doesn't change anything try the things in the description.

**Problems: You've changed to another preset with other settings and another video input and/or camera resolution and you got only the test image from the HDMI2USB stick?**

IMPORTANT: IF THE ENCODER GETS STUCK AND YOU GET ONLY THE TEST IMAGE OF THE HDMI2USB STICK, BECAUSE YOU'VE SWITCHED TO ANOTHER PRESET TRY FOLLOWING. CREATE THE SAME RESOLUTION SETUP AGAIN AND MOVE THE PIP CAMERA INTO ANOHTER CORNER (I know sounds stupid.) AND TRY IT AGAIN! WHAT I'VE DONE WAS EDITING THE VIDEOCONFIG.CFG AND MOVED THE CAMERA TO ANOTHER POSITON (Keywords, topleft, topright, bottomleft, bottomright), BUT DON'T CHANGE ANYTHING ELSE! IF THIS DON'T WORK DO A REBOOT WITH HARD RESET (UNPLUG FROM POWER) BEFORE STREAMING! (I really don't know why this happens and I had the same problem with the Jetson Utilities (some C++ utilities and examples). After some here and there switching I got the video input back.)

### Tested combinations of resolutions, with and with no background:
(Version 0.25-stable, other resolutions may work, too!)

1920x1080 - 16:9 -> 1920x1080 - 16:9 (fullscreen):
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1280x720 - top left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1280x720 - top right
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1280x720 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1280x720 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1024x576 - top left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1024x576 - top right
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1024x576 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 1024x576 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 960x544 - top left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 960x544 - top right
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 960x544 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 960x544 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 640x360 - top left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 640x360 - top right
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 640x360 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1920x1080-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
1920x1080 - 16:9 -> 1920x1080 - 16:9 (with border and/or background):
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1280x720 - top left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1280x720 - top right
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1280x720 - bottom left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1280x720 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1024x576 - top left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1024x576 - top right
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1024x576 - bottom left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 1024x576 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 960x544 - top left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 960x544 - top right
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 960x544 - bottom left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 960x544 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 640x360 - top left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 640x360 - top right
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 640x360 - bottom left
* video in 1920x1080-16:9 - background border, video out 1920x1080-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
1920x1080 - 16:9 -> 1280x720 - 16:9 (full screen):
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1280x720 - top left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1280x720 - top right
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1280x720 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1280x720 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1024x576 - top left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1024x576 - top right
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1024x576 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 1024x576 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 960x544 - top left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 960x544 - top right
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 960x544 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 960x544 - bottom right
------------------------------------------------------------------------------
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 640x360 - top left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 640x360 - top right
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 640x360 - bottom left
* video in 1920x1080-16:9 - full screen, video out 1280x720-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
720x576 PAL 4:3 -> 1920x1080 - 16:9 (with border and/or background, crop main video)
------------------------------------------------------------------------------
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1280x720 - top left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1280x720 - top right
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1280x720 - bottom left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1280x720 - bottom right
------------------------------------------------------------------------------
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1024x576 - top left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1024x576 - top right
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1024x576 - bottom left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 1024x576 - bottom right
------------------------------------------------------------------------------
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 960x544 - top left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 960x544 - top right
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 960x544 - bottom left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 960x544 - bottom right
------------------------------------------------------------------------------
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - top left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - top right
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - bottom left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
720x576 PAL 16:9 -> 1920x1080 - 16:9 (full screen, crop main video)
------------------------------------------------------------------------------
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1920x1080-16:9, cam 640x360 - top left
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1920x1080-16:9, cam 640x360 - top right
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1920x1080-16:9, cam 640x360 - bottom left
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1920x1080-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
720x576 PAL 16:9 -> 1920x1080 - 16:9 (with border and/or background, crop main video)
------------------------------------------------------------------------------
* video in 720x576-16:9 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - top left
* video in 720x576-16:9 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - top right
* video in 720x576-16:9 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - bottom left
* video in 720x576-16:9 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
720x576 PAL 4:3 -> 1280x720 - 16:9 (with border and/or background, crop main video)
------------------------------------------------------------------------------
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1280x720-16:9, cam 640x360 - top left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1280x720-16:9, cam 640x360 - top right
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1280x720-16:9, cam 640x360 - bottom left
* video in 720x576-4:3 - 3.5% border crop - background border, video out 1280x720-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
720x576 PAL 16:9 -> 1280x720 - 16:9 (full screen, crop main video)
------------------------------------------------------------------------------
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1280x720-16:9, cam 640x360 - top left
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1280x720-16:9, cam 640x360 - top right
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1280x720-16:9, cam 640x360 - bottom left
* video in 720x576-16:9 - 3.5% border crop - full screen, video out 1280x720-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------
720x480 NTSC 4:3 -> 1920x1080 (with border and/or background, crop main video)
------------------------------------------------------------------------------
* video in 720x480-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - top left
* video in 720x480-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - top right
* video in 720x480-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - bottom left
* video in 720x480-4:3 - 3.5% border crop - background border, video out 1920x1080-16:9, cam 640x360 - bottom right
------------------------------------------------------------------------------

Not working:
