### Problems and tested combinations of resolutions

**Problems: Some combinations of input resolution and camera position and resolution don't work!**
You will only see the test image of the Macro Silicon 2109 and no camera picture in picture. The script makes use of the hardware video encoders of the Jetson Nano and does not use any of the 128 CUDA cores with Embedded OpenGL for compositing. I can't find any documentation about the hardware video compositor and some combinations don't work and others, with the camera picture in picture in another position in the same resolution may work! The hardware encoder is not free programmable! That's why I add a list of tested presets. I can't test all combinations at once, sry.

**Working combinations of resolutions, with and without background:**
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1280x720 - top left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1280x720 - top right
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1280x720 - bottom left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1280x720 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1024x576 - top left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1024x576 - top right
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1024x576 - bottom left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 1024x576 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 960x544 - top left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 960x544 - top right
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 960x544 - bottom left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 960x544 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 640x360 - top left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 640x360 - top right
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 640x360 - bottom left
* video in 1920x1080 - fullscreen, video out 1920x1080, cam 640x360 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1280x720 - top left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1280x720 - top right
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1280x720 - bottom left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1280x720 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1024x576 - top left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1024x576 - top right
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1024x576 - bottom left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 1024x576 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1280x720, cam 960x544 - top left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 960x544 - top right
* video in 1920x1080 - fullscreen, video out 1280x720, cam 960x544 - bottom left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 960x544 - bottom right
-
* video in 1920x1080 - fullscreen, video out 1280x720, cam 640x360 - top left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 640x360 - top right
* video in 1920x1080 - fullscreen, video out 1280x720, cam 640x360 - bottom left
* video in 1920x1080 - fullscreen, video out 1280x720, cam 640x360 - bottom right
-
* video in 1920x1080 - background border, video out 1920x1080, cam 1280x720 - top left
* video in 1920x1080 - background border, video out 1920x1080, cam 1280x720 - top right
* video in 1920x1080 - background border, video out 1920x1080, cam 1280x720 - bottom left
* video in 1920x1080 - background border, video out 1920x1080, cam 1280x720 - bottom right
-
* video in 1920x1080 - background border, video out 1920x1080, cam 1024x576 - top left
* video in 1920x1080 - background border, video out 1920x1080, cam 1024x576 - top right
* video in 1920x1080 - background border, video out 1920x1080, cam 1024x576 - bottom left
* video in 1920x1080 - background border, video out 1920x1080, cam 1024x576 - bottom right
-
* video in 1920x1080 - background border, video out 1920x1080, cam 960x544 - top left
* video in 1920x1080 - background border, video out 1920x1080, cam 960x544 - top right
* video in 1920x1080 - background border, video out 1920x1080, cam 960x544 - bottom left
* video in 1920x1080 - background border, video out 1920x1080, cam 960x544 - bottom right
-
* video in 1920x1080 - background border, video out 1920x1080, cam 640x360 - top left
* video in 1920x1080 - background border, video out 1920x1080, cam 640x360 - top right
* video in 1920x1080 - background border, video out 1920x1080, cam 640x360 - bottom left
* video in 1920x1080 - background border, video out 1920x1080, cam 640x360 - bottom right
-
* video in 720x480 - 3.5% border crop - background, video out 1920x1080, cam 640x360 - bottom left
