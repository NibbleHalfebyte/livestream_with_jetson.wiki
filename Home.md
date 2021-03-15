For first steps you will need a NVDIA Jetson Nano with preinstalled, hardware accelerated GStreamer, I used JetPack 4.5.1, and a 15 bucks Macro Silicon HDMI to USB video capture stick.

Add at the end of the _default.pa_ file for Pulseaudio in _/etc/pulse_ directory this line to remap the 96KHz PCM mono sound output (stereo encoded in mono) to a pulseaudio stereo source. Change _master=alsa_input.usb-MACROSILICON_USB_Video-02.analog-mono_ to fit with your MacroSilicon 2109 usb stick.

`load-module module-remap-source source_name=macrosilicon-reverse-stereo master=alsa_input.usb-MACROSILICON_USB_Video-02.analog-mono channels=2 master_channel_map=front-right,front-left channel_map=front-left,front-right`


