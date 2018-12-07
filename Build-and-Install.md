Installation
------------
The software install guide here is for Ubuntu 16.04 server only, however, you can run this on older/newer versions of Ubuntu as well as in Docker containers for AWS/Google cloud based deployments.<br>
<br>
cannonbeach@insanitywave:$ sudo apt install git<br>
cannonbeach@insanitywave:$ sudo apt install build-essential<br>
cannonbeach@insanitywave:$ sudo apt install libz-dev<br>
cannonbeach@insanitywave:$ git clone https://github.com/cannonbeach/ott-packager.git<br>
cannonbeach@insanitywave:$ cd ott-packager<br>
cannonbeach@insanitywave:$ make<br>
<br>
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
       --hls        [ENABLE TRADITIONAL HLS TRANSPORT STREAM OUTPUT - NO ARGUMENT REQUIRED]
       --dash       [ENABLE FRAGMENTED MP4 STREAM OUTPUT (INCLUDES DASH+HLS FMP4) - NO ARGUMENT REQUIRED]
       --background [RUN IN BACKGROUND]

Command Line Example Usage:

cannonbeach@insanitywave:$ sudo ./fillet --sources 2 --ip 127.0.0.1:4000,127.0.0.1:4200 --interface lo --window 5 --segment 5 --manifest /var/www/html/hls --identity 1000

This command line tells the application that there are two unicast sources that contain audio and video on the loopback interface.  The manifests and output files will be placed into the /var/www/html/hls directory.  If you are using multicast, please make sure you have multicast routes in place on the interface you are using, otherwise you will *not* receive the traffic.

cannonbeach@insanitywave:$ sudo route add -net 224.0.0.0 netmask 240.0.0.0 dev eth0

You should also be aware that the fillet application creates a runtime cache file in the /var/tmp directory for each instance that is run.  The cache file is uniquely identified by the "--identity" flag provided as a parameter.  It follows the format of: /var/tmp/hlsmux_state_#### where #### is the identifier you provided.  If you want to start your session from a clean state, then you should remove this state file.  All of the sequence numbering will restart and all statistics will be cleared as well.  It is also good practice when updating to a new version of the software to remove that file.  I do add fields to this file and I have not made it backwards compatible.

Background Mode Operation

The background mode operation is geared more for larger scale deployments and has logic in place to restart if problems occur.  It is not entirely finished, but the application can be launched in background mode as follows:<br>
<br>
cannonbeach@insanitywave:$ sudo ./fillet --background<br>
<br>
And it will launch a main "watchdog" process and several worker processes.  The background mode will take "seed" parameters from configuration files that are placed in the /opt/fillet directory.  <br>
<br>
A sample configuration is as follows:<br>
This file is named /opt/fillet/session1.config, where the represents a unique instance of the application.  The number of worker processes that spawn will be based on the number of session configuration files present in the /opt/fillet directory when the application is launched in the background mode.<br>
<br>
; sample configuration file<br>
streams=4<br>
source=0.0.0.0:4000:enp0s25<br>
source=0.0.0.0:4100:enp0s25<br>
source=0.0.0.0:4200:enp0s25<br>
source=0.0.0.0:4300:enp0s25<br>
hls_ts=yes<br>
dash=yes<br>
segment_length=2<br>
window_size=8<br>
rollover=128<br>
manifest=/var/www/html/hls<br>
<br>
API - very primitive at the moment (not available in command line version, only background version)<br>
curl -X POST http://10.0.0.200:51331/stop          (stops the processing)<br>
curl -X POST http://10.0.0.200:51331/start         (starts the processing)<br>
curl -X POST http://10.0.0.200:51331/new           (creates a new background process-TBD)<br>
curl -X POST http://10.0.0.200:51331/respawn       (this kills the process and makes it respawn)<br>
curl -X POST http://10.0.0.200:51331/softrestart   <br>
curl -X POST http://10.0.0.200:51331/hardrestart   (this removes the /var/tmp/hlsmux_state_#### file)<br>
curl -X GET http://10.0.0.200:51331/status         (returns back json formatted status information)<br>
curl -X GET http://10.0.0.200:51331/ping           (should return back a pong)<br>
<br>
<br>
The base port number is 51331 (plan is to make this configurable)<br>
<br>
Troubleshooting
---------------
The following methods are useful to diagnose issues:<br>
****<br>****
****1. Check for streaming network traffic<br>****
****You can use tcpdump (or wireshark) to see if content is coming in on the network.<br>****
****To see all of the UDP traffic on a specific network interface<br>****
****<br>****
****cannonbeach@insanitywave:$ sudo tcpdump -n udp -i eth0<br>****
****17:45:26.293482 IP 10.0.0.5.46439 > 239.192.1.1.4400: UDP, length 1316<br>****
****17:45:26.293987 IP 10.0.0.5.44706 > 239.192.1.1.4200: UDP, length 1316<br>****
****17:45:26.294350 IP 10.0.0.5.44577 > 239.192.1.1.4000: UDP, length 1316<br>****
****17:45:26.294738 IP 10.0.0.5.46439 > 239.192.1.1.4400: UDP, length 1316<br>****
****If you are receiving traffic, it will display information about the packets on the interface.  You need to use Ctrl-C to break out and stop the capture.<br>****
****<br>****
****2. Multicast reception issues<br>****
****<br>****
****Check for the multicast route:<br>****
****cannonbeach@insanitywave:$ sudo route add -net 224.0.0.0 netmask 240.0.0.0 dev eth0<br>****
****<br>****
****Check to make sure your multicast traffic is not being rejected by the kernel:<br>****
****In /etc/sysctl.conf, there are two entries that control reverse-path filtering.  In some instances depending on how your network is setup, you may have to disable reverse-path filtering.  Older variations of Linux had this enabled by default, but it can cause issues with multicast coming from a different subnet.<br>****
****<br>****
****net.ipv4.conf.default.rp_filter=0<br>****
****net.ipv4.conf.all.rp_filter=0<br>****
****<br>****
****You can then run:<br>****
****cannonbeach@insanitywave:$ sudo sysctl -p<br>****
****to reread the /etc/sysctl.conf file.<br>****
