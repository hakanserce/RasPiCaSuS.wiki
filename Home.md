Welcome to the RasPiCaSuS wiki!

# Goal
To build a catadioptric 360 degree network enabled/smart surveillance camera.

# Preliminary steps

## Live Streaming with Raspberry Pi

* Installed Raspian to Raspberry Pi v3
* Success on LAN video streaming (using https://github.com/hakanserce/RPi_Cam_Web_Interface)
 * Very low latency (~1 second)
 * Very easy to setup
 * auto starts
 * web interface (works on mobile devices as well)
* Compiled and installed ffmpeg (required for the following steps)
 * Mostly based on https://www.bitpi.co/2015/08/19/how-to-compile-ffmpeg-on-a-raspberry-pi/
 * Enabled multi-core using `make -j 6` as suggested in a comment
 * Enabled H/W acceleration using `--enable-omx --enable-omx-rpi` to `./configure` options (usage via `-c:v h264_omx`)
 * Compilation took 25-30 minutes
* Success on HLS Live Streaming on LAN (using https://github.com/hakanserce/psips/blob/master/examples/hls.sh)
 * 20-30 seconds latency
* Success on Youtube Live Streaming (using https://gist.github.com/hakanserce/dae9e1868a11e24dd4e7eab0b21f1fa0#file-youtubelivestreamfromraspi-md)
 * Free live streaming with youtube private streams (not ideal)
 * 10-15 seconds latency
* **TODO:** MPEG DASH Live Streaming on LAN
* **TODO:** MPEG DASH Live Streaming via AWS S3

## Experimentation with a convex mirror or highly reflective surface (catadioptric element)
* Finding highly reflective, optical quality convex mirrors is not easy, I will try my chances with a christmas tree ornament first (seems better than many other cheap options as a starter)

