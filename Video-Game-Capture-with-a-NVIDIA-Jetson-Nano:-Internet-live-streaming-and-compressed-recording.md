## Video Game Capture with a NVIDIA Jetson Nano: Internet live streaming and compressed recording

![](https://lh3.googleusercontent.com/6gzVH52xuOlpOjrZZbalT2G9qSxjmk8e6HStkdvN_-etbKArIRZzvQ9k0DVHK_d6Nd2TRVZe6utsHDQywuWhxokdApkVI7KPvi6QYY3pRZkkah7lXXY83sbGFT7f5SJRUdStzqkOCL14jhDFYwq3pIcM_VSDRGQ6A2I0LYuYO2E1aY6UpXyTKACZpXLe98jHlv47ovN0QSLXQmTrtvFsALbztPbOlX4HaHEgC8PKidAedNR1TDDzZMNQLqEaKf8xbgQV2E3DbrlgjQxg8XLO4Jgrvk9nL5MYVASg1YvoWGUBNuo75nFeGFL-Ea5GmkRZ2aOwE0F-aIcaLJlpfpu0AOkBGM8p71LeUNGVhYrzKQJQdUVtgDQcrOjB-KSG4_boBJUd_3OOQvHNPmg7aYDXFYiXBHCBv9PsUhULtrm1-A4Rvlos3PBvH-sCEOVujUr-PaB4iqH5YUF8VirzPk3thWxJn313ApyfDKmiExrmk1oDOuWbGAc3Jz48BnvTxsdA_J9ly7d2kKK5clJEUyxABsLtja0LhNgRue9iFhqT6bTQs3d-p33QoSIGIv2doVaMHtbHIjgsQFqZ7DAqUgckxe1pTC6LSQCckL1Xi7sYCL14xgFM21CjsFcr4wEyztnlDxiZeiFEnCayvJhcICFb_m0h9dJJXNlXiwaLLRLLcTeqzHJZMaskEWaQRcHYv4V6wbe50Yxap3woxHeY=w1203-h556-no?authuser=0)

For first steps you will need a NVDIA Jetson Nano 4 GB with preinstalled, hardware accelerated GStreamer. I used JetPack 4.5.1, and a 15 bucks Macro Silicon HDMI to USB video capture stick. Other HDMI capture devices, CSI2 camera connector or USB and USB sound cards, which are supported by Video 4 Linux 2 on Ubuntu Linux 18.04, may work (at your own risk).

For sound in and out you could use the Behringer UCA202 and plug in the game console, a mixer or whatever you want. It works out of the box with the NVIDIA Jetson Nano.

A Raspberry Pi 3b+ Micro-USB power supply will work, but it's better you buy a power supply with barrel jack (5.5 mm outside, 2.1 mm inside, 5 Volt, equal or greater 3 Ampere). Don't disable the WiFi power management of the Intel 8265AC M.2 WiFi module of the Jetson Nano without a heat sink on the WiFi module!

Add at the end of the _default.pa_ file for Pulseaudio in _/etc/pulse_ directory this line to remap the 96KHz PCM mono sound output (stereo encoded in mono) to a pulseaudio stereo source. Change _master=alsa_input.usb-MACROSILICON_USB_Video-02.analog-mono_ to fit with your MacroSilicon 2109 usb stick.

`load-module module-remap-source source_name=macrosilicon-reverse-stereo master=alsa_input.usb-MACROSILICON_USB_Video-02.analog-mono channels=2 master_channel_map=front-right,front-left channel_map=front-left,front-right`

If you use the Behringer UCA202 or other devices, you can list the name of the audio output (sinks) with:
`pacmd list-sinks | grep -e 'index:' -e device.string -e 'name:'`

The audio inputs for the Behringer and other devices:
`pacmd list-sources | grep -e 'index:' -e device.string -e 'name:'`

Download the shell script, _livestream_with_jetson.sh_, (try _git clone https://github.com/NibbleHalfebyte/livestream_with_jetson.git_ in your home directory,) and make the script executable with _chmod ug+x livestream_with_jetson.sh_.
Open the script in an text editor of your choice and search for the variable _STREAM_KEY="<your_streaming_key>"_ and change _<your_streaming_key>_ to the stream key of your Twitch account in the account settings.
Next change the script variable _LIVE_SERVER="<see_server_list_for_your_country>"_. Change _<see_server_list_for_your_country>_ to a server for stream ingestion, see https://stream.twitch.tv/ingests/ for a list of Twitch servers. Enter the full path! You can use Facebook and YouTube servers, too. To run the script open a xterminal window in the directory where you've downloaded the script and type _./livestream_with_jetson.sh_ and enter. Follow the dialog of the shell script.

The default input resolution is set with the variables _SCREEN_WIDTH=1920_, _SCREEN_HEIGHT=1080_ and limited to 30 fps at 1080p. With input resolution less or equal 1280x720 pixels you can set the _INPUT_FRAMERATE=30_ variable to _INPUT_FRAMERATE=60_ fps in the output stream. The screen size is cropped about 3.5% to the safe area of a TV and upscaled to 1920x1980 (HD). If you use 60 fps and 1280x720, change the _DISPLAY_WIDTH=1920_ and _DISPLAY_HEIGHT=1080_ shell script variable to _DISPLAY_WIDTH=1280_, _DISPLAY_HEIGHT=720_. Doing so is very important or you use the default 30 fps.
You can change the output bitrate in the script from the default 4.5 mbit/s up to 6 mbit/s or set it lower.

(At the end of the gstreamer command is a comment for hard disk recording the stream parallel to the live stream. For an usb hard drive you'll need a 5 Volt greater 4 Ampere barrel jack power supply. The hard drive can consume up to 10 Watts when it starts spinning!)

Have fun!
