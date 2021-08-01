# Video Game Capture with a NVIDIA Jetson Nano: Internet live streaming and compressed recording

Stream video games live with this [Linux](http://www.linux.org/) script to [Twitch TV](http://www.twitch.tv/) (or [YouTube](http://www.youtube.com/) with some modifications) and capture the video on usb memory stick or usb hard drive. This script is written for [NVIDIA Jetson Nano](http://developer.nvidia.com/embedded/jetson-nano-developer-kit) and makes use of the NVENC, NVJPEG hardware decoder and encoder units of the Jetson Nano. It captures any video game content from 480p to 1080p and encodes it into high quality H.264 video with 1080p@30 or 720p@30, AAC sound, into a Flash video container with a bandwidth of 4.5 mbits or 3.5 mbits for transfer to an ingest server.

You need a NVIDIA Jetson Nano 4GB with display, keyboard, mouse and running X-Server. Flash a SD card (>32 GB) with [Jetpack](http://developer.nvidia.com/embedded/jetpack) 4.5.1 [Ubuntu](http://ubuntu.com/) 18.04 Linux for Jetson Nano. All you need is included in Jetpack 4.5.1. Then you need a USB sound card with some adapters, a [Macro Silicon 2109](https://www.youtube.com/watch?v=R4SXJMNywL4) HDMI2USB stick for around 15 $/€, a [Logitech C270](http://www.logitech.com/de-de/product/hd-webcam-c270) or better webcam with MJPEG video support and a USB3 memory stick or hard drive for recording (optional). A USB3 hub is a good investment, because the Jetson Nano 4 GB has only four USB3 inputs. **Very important: Don't forget to buy a 5.5 mm, 2.15 mm barrel jack power supply with minimal 5 Volt, 4 Ampere, (20 Watt,) if you use magnetic hard disc drives (up to 10 Watt for spin up from standby)!**

**List of equipment and tested:**
* NVIDIA Jetson Nano (4GB) with Jetpack 4.5.1 on SD card
* Macro Silicon 15 $/€ 2109 HDMI2USB video capture stick
* [Behringer UCA 202](http://www.behringer.com/product.html?modelCode=P0484) USB sound card (with external TOS too stereo Cinch or HDMI too Stereo Cinch extractor)
* Logitech C270 USB webcam (or better with MJPEG support)
* A video gaming device with up to 1080p output (PC, Xbox One, Xbox 360, Xbox, Playstation 1/2/3/4, Sega, Nintendo)
* optional, analog video to HDMI converters
* optional, Intel 8265NGW WiFi/Bluetooth Key-E M.2 module (others won't work with Ubuntu 18.04)

![Livestream with Jetson Rig](http://scontent-frt3-1.xx.fbcdn.net/v/t1.6435-9/170026888_1664290063959251_8379130102761248839_n.jpg?_nc_cat=102&ccb=1-3&_nc_sid=0debeb&_nc_ohc=9zdgWlYZ7PwAX_rUsFa&_nc_ht=scontent-frt3-1.xx&oh=9087833a8ba238efe07e63ea6e25ebc3&oe=60927087)

That's only important for people with different video sources and retro gaming consoles.

**Problems: You've changed to another preset with other settings and another video input and/or camera resolution and you got only the test image from the HDMI2USB stick?**

**IMPORTANT: IF THE ENCODER GETS STUCK AND YOU GET ONLY THE TEST IMAGE OF THE HDMI2USB STICK, BECAUSE YOU'VE SWITCHED TO ANOTHER PRESET TRY FOLLOWING. CREATE THE SAME RESOLUTION SETUP AGAIN AND MOVE THE PIP CAMERA INTO ANOHTER CORNER (I know sounds stupid.) AND TRY IT AGAIN! WHAT I'VE DONE WAS EDITING THE VIDEOCONFIG.CFG AND MOVED THE CAMERA TO ANOTHER POSITON (Keywords, topleft, topright, bottomleft, bottomright), BUT DON'T CHANGE ANYTHING ELSE! IF THIS DON'T WORK DO A REBOOT WITH HARD RESET (UNPLUG FROM POWER) BEFORE STREAMING!**
(I really don't know why this happens and I had the same problem with the Jetson Utilities (some C++ utilities and examples). After some here and there switching I got the video input back.)

If you got everything plugged and together, log into your Jetson Nano. Create a user account with a home directory. Open an xterminal (or command line window) and enter, `git clone https://github.com/NibbleHalfebyte/livestream_with_jetson.git`, which will download the shell script into the directory `/home/<your user name>/livestream_with_jetson`. Change into this directory with cd (for change directory), `cd livestream_with_jetson` (TAB key will complete file and directory names). This directory includes _bg_black.0000.jpg_ (black background JPEG picture), _grid.0000.jpg_ (simple grid b/w background), _ingest_server.lst_ (a text copy of [http://twitchstatus.com/](https://twitchstatus.com/), a GNU Public Licence text, a _README.md_ text and the shell script _livestream_with_jetson.sh_.
Make the shell script executable with the command `chmod a+x livestream_with_jetson`. After you've typed it check with `ls -l` (list with list option) if the script is executable. The output should look like: `"-rwxrwxr-x 1 yourname yourgroup 104136 Apr  3 14:07 livestream_with_jetson.sh"`. Run (start) the script from your terminal window inside its directory by typing `./livestream_with_jetson.sh` and pressing the return (or enter) key. The shell script is written in _POSIX_ shell (file ending `.sh` for _shell_ like _Royal Dutch_. (This oil company.)) and not bash, ash, zsh etc. A shell script is the UNI* version of a batch program under DOS.

![With animated background, down scaled and webcam: Dishonored 2](http://scontent-frt3-2.xx.fbcdn.net/v/t1.6435-9/169995093_1664399730614951_4206250421478477522_n.jpg?_nc_cat=103&ccb=1-3&_nc_sid=0debeb&_nc_ohc=oddu02rgtZoAX97ScZH&_nc_ht=scontent-frt3-2.xx&oh=6a3c68ec59360f815cbb3deea1bd6afd&oe=6092D38F)

The script will ask you a few questions and copy some files from its installation directory to `/home/<your username>/.config/livestream_with_jetson_conf`, which is a hidden configuration directory in your home directory (You can list it from there with `ls -al` and change into it with `cd`.). Please, if you install a new version of _livestream_with_jetson.sh_, backup and delete the file _videoconfig.cfg_ in this directory, `mv videoconfig.cfg videoconfig.cfg~` (move file to another directory or file name). Some details in the config file may have changed and can cause problems.

The first two things the script asks for is your Twitch stream key from your payed (or included in Amazon Prime) Twitch account dashboard and the which ingest server you want to use for your country. Write the stream key (copy and paste) into the terminal and it will be saved into the config directory. Next it shows you a list of ingest servers (from the file _ingest_server.lst_). Choose one in your region. It will be saved into the config directory for the next run or you can change both things with the next run of the script. When you start the script next time it will ask you _YES_ or _no_ for changing the stream key or ingest server.

The script lists some hardware in the x-terminal. Feel free to scroll up in the text with your mouse wheel and check the output. The script makes sometimes short breaks of seven seconds (It has to do with Video for Linux commands.). Please, be patient.
In the next dialog the script asks you about _START_, _change_ or _quit_. You see the number of the last preset you've chosen from the last script run. You can proceed and start with the last settings, if you want. You can create a new preset and it will be saved to the other presets in videoconfig.cfg (in case you have different consoles with different video output resolutions or you want different screen layouts and record the video or not). Or, you can exit the script at this point.

When you choose _change_ you see a list of presets (scroll up to see all or change the size of the window). The standard preset is figure one with 1920x1080p video in and 1920x1080p@30 video out to the ingest server. Figure one can't be deleted. Write figure _2_ (see _2) NEW (Create a new preset)_ in the text window) to create a new preset (video configuration). By writing _DELETE_ and pressing return or enter you can delete the current preset you've been switched to (See the number in the the text line _Your current configuration is set to no._.). By typing a number from the preset list and return (or enter) you can change to this preset.

The first question for a new preset is your main video input or frame grabber. In Linux every hardware device has a file in the directory structure in the `/dev` directory. Read the script text and check if the `/dev/video*` (* number) is your HDMI to USB capture stick. Write yes, if so or write the path into the script. E. g. `/dev/video0`, if your webcam is _/dev/video1_ or in case you use more than one frame grabber device.

Choose a figure from the table of possible input resolutions and press return (or enter). You can choose between 16 to 9 and 4 to 3 aspect ratio for old gaming consoles.
If you use analog video input converted to HDMI with a converter you must crop the border of the video signal. Choose _YES_ or _no_ for cropping the border of the screen about 3.5%.

![Screen crop with border, 4:3 aspect ratio and webcame: Mace Griffin: Bounty Hunter](http://scontent-frt3-1.xx.fbcdn.net/v/t1.6435-9/170084422_1664399773948280_3465332716049715356_n.jpg?_nc_cat=104&ccb=1-3&_nc_sid=0debeb&_nc_ohc=MWpP62NwpKwAX9tSAiY&_nc_ht=scontent-frt3-1.xx&oh=1184c9437c59c521f98bcd2ed7f66c60&oe=6093D666)

Next you can choose between 1080p30 or 720p30 highly compressed H.264 video out to the ingest server. 1080p will be transmitted with 4.5 mbits and 720p with 3.5 mbits.

In the next dialog you will be asked about brightness, contrast, saturation and hue of the capture input. The image may be to dark with the cheap Macro Silicon 2109 frame grabber.

I prefer (Macro Silicon 2109 15 bucks capture stick):
* brightness=1 (default is too dark)
* contrast=127 (default is too high)
* saturation=137 (default is too high)
* hue=0 (default)

You will see 20 seconds the video signal from the capture card in an full screen overlay. Please, be patient. After, you can write _ok_ or re-_adjust_ the image. That's a little bit time consuming, because what you see on screen can vary with the result you see streamed on Twitch! Note values you think they are ok. And, be careful if you try to edit the values with an text editor directly in the _videoconfig.cfg_ file!

Now you are asked about a border around your main video from the frame grabber and a background picture. The default background is in any case this black JPEG picture, which came with the download from Github. If you try _yes_, enter the full path to a directory with the custom background, mostly `/home/<your username>/Pictures` (Don't use the tilde '~' short cut for the file path!). The filename of the image should include zeros, like picture-0000.jpg or image.000.jpg. Rename your image file. The image should have a HD/HD Ready format, 1080p/720p e. g. The filename you have to enter now differs from the real filename! Your image file has the name `image-0000.jpg`, then you must write into the scripts dialog for the filename `image-%04d.jpg`! **This is very important!** Or, another example. Your image filename is `cup.000.jpg`, then the name in the script must be `cup.%03d.jpg`! This is because the image is looped with 30 frames per second and you can do more. You can use sequences of JPEG images, numbered e. g. _sofa-0000.jpg_, _sofa-0001.jpg_, _sofa-0002.jpg_..., which will give an background animation played in a row in an endless loop starting with image zero. (In this sofa you must type _sofa-%04d.jpg_ into the scripts dialog.) Remember, 30 picture are a second. For one minute of animation you will need 1800 JPEG pictures! Make use of an CGI animation program to do this.

The next thing are the webcam settings. Read the devices list in the text and set the path to the webcam, e. g. `/dev/video1` in the most cases, or type _yes_. Choose a lower resolution for the web cam. The resolution in the video stream is scaled down to 480x270p@30 picture in picture for 1080p output. Now choose the figure in the list for the camera pip position. You can choose between the four screen corners.
The next dialog will adjust the cameras brightness and so on like before for the frame grabber. The picture adjustments won't work with the Logitech C270 (for me). With newer Logitech webcams it should work. You will see 20 seconds an onscreen overlay with the camera video.
Write _ok_ into the text line to accept or _adjust_ for re-adjustment of the camera settings.

After that you will be asked to record your live stream to disc or memory stick. Try _no_ or _YES_. With _YES_ you'll be asked about the full path to the recording directory, e. g. `/media/<your username>/<your storage name>/<your storage directory>`.

Be patient. Write the correct path to the recording directory. If you make a mistake, you can only delete the wrong preset and redo a new one. **Don't use CTRL+C to exit the script in the preset configuration!** **This will end in a corrupted _videoconfig.cfg_ file!**

The script will switch to the newly created preset. You can also switch to another preset at this point.

Type _START_ to begin with the live stream. Be patient, you will see an onscreen overlay of your webcam. Write _ok_, last chance to get the webcam into position, or _quit_ for exiting the script. You will see next a full screen window with the video from the frame grabber. The video stutters and will take 10 seconds. Please, be patient. It's to reset the video pipeline of GStreamer!
Last, you'll be asked to _START_ or _quit_ the live stream. Your chance or your last for career as newbie.

Have fun!

**Important tips:**
The Ubuntu version for Jetson Nano has power savings enabled, because most people built edge applications and robots with it. To unlock the full CPU speed you must switch the power mode to MAXN. (Top left corner of the deskop, where you see NVIDIA symbol in the top menu bar.) It's better to run `jetson_clocks` from the commandline to disable dynamic clocking of the CPU, GPU and accelerator units. You can put it into a start up script `/etc/rc.local` to run it after every reboot.
**Don't do any other task with the Jetson Nano**, when you run _livestream_with_jetson.sh_. It's an embedded computer and has not much more CPU compute power than a Raspberry Pi (4x1.5 GHz ARM Cortex). The only difference are the 128 CUDA GPU cores and the NVENC, NVDEC, NVJPEG co-processing units. The main task of the CPU is memory management and shuffling data to the co-processor units!

![Fullscreen with webcam: Dishonored 2](http://scontent-frx5-1.xx.fbcdn.net/v/t1.6435-9/169790752_1664399657281625_4415532849553762887_n.jpg?_nc_cat=100&ccb=1-3&_nc_sid=0debeb&_nc_ohc=tVAYdTGTdAMAX_DxBD8&_nc_ht=scontent-frx5-1.xx&oh=efe716470d09a87f7e7e1bb498b227bf&oe=6094BC6F)