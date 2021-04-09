### Problems and tested combinations of resolutions

**Problems: Some combinations of input resolution and camera position and resolution don't work!**
You will only see the test image of the Macro Silicon 2109 and no camera picture in picture. The script makes use of the hardware video encoders of the Jetson Nano and does not use any of the 128 CUDA cores with Embedded OpenGL for compositing. I can't find any documentation about the hardware video compositor and some combinations don't work and others, with the camera picture in picture in another position in the same resolution may work! The hardware encoder is not free programmable! That's why I add a list of tested presets. I can't test all combinations at once, sry.

### Working combinations of resolutions, with and with no background (tested version 0.21-4):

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
