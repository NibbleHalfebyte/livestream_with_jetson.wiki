Stream video games live with this Linux script to Twitch (or YouTube with some modifications) and capture the video on usb memory stick or usb hard drive. The script is written for NVIDIA Jetson Nano and makes use of the NVENC, NVJPEG hardware decoder and encoder units of the Jetson Nano. It captures any video game content from 480p to 1080p and encodes it into high quality H.264 video with 1080p@30 or 720p@30 with a bandwidth of 4.5 mbits or 3.5 mbits for transfer to an ingest server.

You need a NVIDIA Jetson Nano 4GB with display, keyboard and running X-Server. Flash a SD card (>32 GB) with Jetpack 4.5.1 Ubuntu 18.04 Linux for Jetson Nano. All you need is included in Jetpack 4.5.1. Next you need a USB sound card with some adapters, a Macro Silicon 2109 HDMI2USB stick for around 15 $/€, a Logitech C270 or better webcam with MJPEG video support and a USB3 memory stick or hard drive for recording (optional). A USB3 hub is a good investment, because the Jetson Nano 4 GB has only four USB3 inputs. **Very important: Don't forget to buy a 5.5 mm, 2.15 mm barrel jack power supply with minimal 5 Volt, 4 Ampere, (20 Watt,) when you try to use magnetic hard disc drives!**

**List of equipment and tested:**
* NVIDIA Jetson Nano (4GB) with Jetpack 4.5.1 on SD card
* Macro Silicon 15 $/€ 2109 HDMI2USB video capture stick
* Behringer UCA 202 USB sound card (with external TOS too stereo Cinch or HDMI too Stereo Cinch extractor)
* Logitech C270 USB webcam (or better with MJPEG support)
* A video gaming device with up to 1080p output (PC, Xbox One, Xbox 360, Xbox, Playstation 1/2/3/4, Sega, Nintendo)
* optional, analog video to HDMI converters
* optional, Intel 8265NGW WiFi/Bluetooth Key-E M.2 module (others won't work with Ubuntu 18.04)

If you got everything plugged and together, log into your Jetson Nano. Create a user account with a home directory. Open an xterminal (or command line window) and enter, `git clone https://github.com/NibbleHalfebyte/livestream_with_jetson.git`, which will download the shell script into the directory `/home/<your user name>/livestream_with_jetson`. Change into this directory with cd (for change directory), `cd livestream_with_jetson` (TAB key will complete file and directory names). This directory includes _bg_black.0000.jpg_ (black background JPEG picture), _grid.0000.jpg_ (simple grid b/w background), _ingest_server.lst_ (a text copy of [http://twitchstatus.com/](https://twitchstatus.com/), a GNU Public Licence text, a _README.md_ text and the shell script _livestream_with_jetson.sh_.
Make the shell script executable with the command `chmod a+x livestream_with_jetson`. After you've typed it check with `ls -l` (list with list option) if the script is executable. The output should look like: `"-rwxrwxr-x 1 yourname yourgroup 104136 Apr  3 14:07 livestream_with_jetson.sh"`. Run (start) the script from your terminal window inside its directory by typing `./livestream_with_jetson.sh` and pressing the return (or enter) key. The shell script is written in _POSIX_ shell (file ending `.sh` for _shell_ like _Royal Dutch_. This oil company).


