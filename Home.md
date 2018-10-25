------------
Introduction
------------
This application is used to ingest *live* MPEG2 transport streams (containing H264/HEVC video and AAC audio) carried over UDP (Multicast or Unicast) for repackaging into HTTP Live Streaming (HLS) (both TS and MP4) and DASH output container formats.  The application serves only as a repackaging solution and not as a full origin server.  If you require an origin server for your deployment, examples of basic integration with the Nginx and Apache based web servers will be provided, but full configuration of those servers are outside the scope of these instructions.

Current Status Update (as of 10/25/2018)
--------------------------------------------
The fillet application is intended to package live content for HLS(TS), HLS(fMP4) and DASH(fMP4) however support for all three combinations is not entirely finished.  The most complete packaging implementation is for the standard HLS(TS).  I am still adding features and debugging the fragmented MP4 output for HLS and DASH modes.  I have enabled all packaging modes by default in the application, but will soon expose these as different configuration options.  You could then run several instances of the fillet application with different parameters and output stream combinations (i.e., have a mobile stream group and a set top box stream group with some streams overlapping).  If you do run multiple instances using the same source content, you will want to receive the streams from a multicast source.

The HLS(TS) mode is robust and is running in some production environments today.  The fragmented MP4 output modes are not fully ready for production, but feel free to experiment and provide feedback.  The HLS(TS) output mode is very reliable and can handle stream discontinuities quite well.  I started developing this packager because there wasn't anything budget friendly available that would reliably work in a production environment.  A lot of people I work with don't have million dollar budgets.  I am hoping to also make this as simple as possible to setup and use.

Finally, the HLS(TS) mode that is implemented in the fillet application writes out *separate* video and audio transport stream files and signals them in *separate* manifests.  I implemented the packaging of the audio and video in a file rotation so that the older files are replaced by newer files.  The rollover point is controlled in the code and is set to 128 files.  One of the additional features of the fillet application is its resiliency to source stream discontinuities and/or signal interruptions.  I take advantage of the #EXT-X-DISCONTINUITY flag in the manifest to deal with these types of situations so that the player doesn't have to restart or get into a strange state.  I am also caching some of the context data in /var/tmp with a filename of hlsmux_state_#####, where ##### is the instance identity as you will see in the usage guidelines.  If you want to restart the sequence numbering, you can delete this state file in /var/tmp when the application is not running.

An example of the manifest files that are written is shown below:<br>
cannonbeach@insanitywave:$:/var/www/html/hls# more video0.m3u8<br>
#EXTM3U<br>
#EXT-X-VERSION:6<br>
#EXT-X-MEDIA-SEQUENCE:14740<br>
#EXT-X-TARGETDURATION:5<br>
#EXTINF:5.01,<br>
video_stream0_20.ts<br>
#EXTINF:5.01,<br>
video_stream0_21.ts<br>
#EXTINF:4.99,<br>
video_stream0_22.ts<br>
#EXT-X-DISCONTINUITY<br>
#EXTINF:5.01,<br>
video_stream0_23.ts<br>
#EXTINF:5.01,<br>
video_stream0_24.ts<br>
#EXTINF:4.99,<br>
video_stream0_25.ts<br>
<br>
cannonbeach@insanitywave:$:/var/www/html/hls# more audio0_substream0.m3u8<br>
#EXTM3U<br>
#EXT-X-VERSION:6<br>
#EXT-X-MEDIA-SEQUENCE:14740<br>
#EXT-X-TARGETDURATION:5<br>
#EXTINF:5.01,<br>
audio_stream0_substream_0_20.ts<br>
#EXTINF:5.01,<br>
audio_stream0_substream_0_21.ts<br>
#EXTINF:4.99,<br>
audio_stream0_substream_0_22.ts<br>
#EXT-X-DISCONTINUITY<br>
#EXTINF:5.01,<br>
audio_stream0_substream_0_23.ts<br>
#EXTINF:5.01,<br>
audio_stream0_substream_0_24.ts<br>
#EXTINF:4.99,<br>
audio_stream0_substream_0_25.ts<br>

At the present time, only command line execution is available.

Installation
------------
The software install guide here is for Ubuntu 16.04 server only, however, you can run this on older/newer versions of Ubuntu as well as in Docker containers for AWS/Google cloud based deployments.

cannonbeach@insanitywave:$ sudo apt install git

cannonbeach@insanitywave:$ sudo apt install build-essential

cannonbeach@insanitywave:$ git clone https://github.com/cannonbeach/ott-packager.git

cannonbeach@insanitywave:$ cd ott-packager

cannonbeach@insanitywave:$ make

The above steps will compile the application (it is named "fillet").  Please ensure that you already have a basic development environment setup.  

The fillet application must be run as a user with *root* privileges, otherwise it will *not* work.

usage: fillet [options]

       --sources    [NUMBER OF ABR SOURCES - MUST BE >= 1 && <= 10]
       --ip         [IP:PORT,IP:PORT,etc.] (Please make sure this matches the number of sources)
       --interface  [SOURCE INTERFACE - lo,eth0,eth1,eth2,eth3]
                    If multicast, make sure route is in place (see note below)
       --window     [WINDOW IN SEGMENTS FOR MANIFEST]
       --segment    [SEGMENT LENGTH IN SECONDS]
       --manifest   [MANIFEST DIRECTORY "/var/www/html/hls/"]
       --identity   [RUNTIME IDENTITY - any number, but must be unique across multiple instances of fillet]
       --background [RUN IN BACKGROUND - NOT YET FULLY SUPPORTED]

Example:

cannonbeach@insanitywave:$ sudo ./fillet --sources 2 --ip 127.0.0.1:4000,127.0.0.1:4200 --interface lo --window 5 --segment 5 --manifest /var/www/html/hls --identity 1000

This command line tells the application that there are two unicast sources that contain audio and video on the loopback interface.  The manifests and output files will be placed into the /var/www/html/hls directory.  If you are using multicast, please make sure you have multicast routes in place on the interface you are using, otherwise you will *not* receive the traffic.

cannonbeach@insanitywave:$ route add -net 224.0.0.0 netmask 240.0.0.0 dev eth0

Troubleshooting
---------------
TODO

Security/Encryption
-------------------
TODO

Features List
-------------------------

MP4 output mode (HLS and DASH)
HEVC repackaging
Background mode (run as Linux service)
REST API
Apache/Nginx integration guide (documentation)
Widevine integration
AC3 audio (combo AC3 and AAC)
WebVTT caption output
TTML caption output
WebDAV publishing
Archiving mode
Docker container deployment instructions
Ad-insert
Blackout
Dynamic segment sizes

Hardware Recommendations
------------------------
TODO

Commercial Usage
----------------
The application is free to use for commercial and/or private deployments.  I do offer fee based consulting so please send me an email if you are interested in retaining me for any support issues or feature development.



