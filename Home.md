Welcome to the ott-packager wiki!

**This project is still under development - first free release has not been made yet, however, please feel free to help with testing.**

------------
Introduction
------------

This free application is used to ingest *live* MPEG2 transport streams (containing H264/HEVC video and AAC audio) carried over UDP (Multicast or Unicast) for repackaging into HTTP Live Streaming (HLS) (both TS and MP4) and DASH output container formats.  The application serves only as a repackaging solution and not as a full origin server.  If you require an origin server for your deployment, examples of basic integration with the Nginx and Apache based web servers will be provided, but full configuration of those servers are outside the scope of these instructions.

The software install guide here is for Ubuntu 16.04 server only, however, you should be able to run this on older versions of Ubuntu and also in Docker containers for AWS/Google cloud based deployments.

cannonbeach@insanitywave:$ sudo apt install git

cannonbeach@insanitywave:$ sudo apt install build-essential

cannonbeach@insanitywave:$ git clone https://github.com/cannonbeach/ott-streaming-packager.git

cannonbeach@insanitywave:$ cd ott-streaming-packager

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
       --background [RUN IN BACKGROUND - NOT YET SUPPORTED]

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
Language code passthrough to manifest

MP4 output mode (HLS and DASH)

HEVC repackaging

Background mode (run as Linux service)

REST API

Apache/Nginx integration guide (documentation)

Widevine(?) integration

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