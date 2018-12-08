------------
Introduction
------------
This application is intended to serve as a reliable and scalable OTT streaming repackager to deliver content as part of an overall media streaming platform.  There are two key variations of OTT streaming technologies that this software accommodates:
<br>
1.  HLS (HTTP Live Streaming) - most notably developed by Apple and very widely supported<br>
2.  DASH (Dynamic Adaptive Streaming over HTTP) - developed more traditionally by a consortium<br>
<br>
HLS is probably the most widely used variation and is supported by an extremely large ecosystem of devices.  It works in browsers, set top boxes, phones/tablets, etc.  DASH is also used but has a much more limited deployment footprint.  It is also much more feature rich and is difficult to easily get comprehensive player interoperability.  DASH is still not at the same level of maturity as HLS, but it is slowly gaining ground.<br>
<br>
HLS started out as a transport stream based format that leveraged the traditional MPEG based broadcast standards.  This made a lot of sense when Apple first deployed this model since a lot of content was already packaged in transport streams, analysis tools were readily available and it is very well understood by a large audience.  It has been in use for a very long time!  DASH has taken a slightly different approach by adopting the fragmented MP4 file format that I believe was originally developed by Apple (DASH does specify that you can use transport stream, but I don't think anyone actually does?).  Having two different standards can really complicate deployment models, especially when some devices support one type and other devices support the other.  It can get even more complicated when DRM and encryption are involved.  Over the course of the last year or so, Apple has also announced support for the fragmented MP4 file format as part of their HLS specification.  This should hopefully simplify things.  There is an industry initiative known as the Common Media Application Format (CMAF) that intends to put some common ground between HLS and DASH, but full scale adoption of it is still not there.  At least by standardizing on one common file format that works for both HLS and DASH it helps to minimize the required resources.<br>

<br>
The most widely supported combination of protocols and codecs is transport stream based HLS with H.264 video codec and AAC audio codec.  There are some devices supporting the newer HEVC video codec (mostly targeting 4K video!) and some devices that support the AC3 audio codec as well.  VP9 and AV1 are also excellent alternative video codecs, but support for these in different end user devices is hit/miss.  HLS with H.264 video and AAC audio is the best approach to reach the largest audience and should be your primary focus for deploying a service.  Additional modes using DASH with other codecs can be included as supplemental media streams to target different devices and/or operational models, but should only be included if needed.<br>
<br>
With this application, you can ingest *live* MPEG2 transport streams (containing H264/HEVC video and AAC audio) carried over UDP (Multicast or Unicast) for repackaging into HTTP Live Streaming (HLS) (both TS and MP4) and DASH output container formats.  The application serves only as a repackaging solution and not as a full origin server or transcoder (at least for now!).  <br>
<br>
An OTT streaming platform typically has four key system components:<br>
**1.  Encoder/Transcoder (ffmpeg or commercial encoding solution)**<br>
The encoder/transcoder will convert the input stream into a set of output streams compatible with HLS- H.264 video streams and AAC audio streams in transport streams.<br>
<br>
**2.  Packager (fillet - this application)**<br>
The packager will be responsible for fragmenting/segmenting the source stream into smaller time/frame aligned chunks of content that can easily be served through a HTTP based web server for delivery to end devices.<br>
<br>
**3.  Origin Server (apache or nginx)**<br>
This server is responsible for caching all of the content that the packager produces and makes it readily available for the edge.  Archiving of content can be done here along with advanced PVR capabilities.<br>
<br>
**4.  Edge Server (apache or nginx)**<br>
This server is responsible for caching and delivering all of the content to the end devices/players.  Ad insertion is typically done here since it can be done on a per device/user level if needed.  It is also possible to do ad insertion upstream as well, but it'll be less targeted/customized.<br>
<br>
If you require an origin server for your deployment, examples of basic integration with the Nginx and Apache based web servers will be provided, but full configuration of those servers are outside the scope of these instructions (at least for now).  HLS and DASH are both HTTP based and it is recommended that your service be deployed using HTTPS for best security.  ffmpeg is a free and widely used encoder/transcoder that is more than capable of producing high quality streams that can be used with fillet.  In addition, ffmpeg does have some packaging capabilities builtin and can be used for HLS based streaming/segmenting independently.<br>
<br>

Current Status Update (as of 12/05/2018)
--------------------------------------------
The fillet application is intended to package live content for HLS(TS), HLS(fMP4) and DASH(fMP4).  The most complete packaging implementation is for the standard HLS(TS).  I am still adding features such as WebVTT for the fragmented MP4 based outputs.  The packaging modes need to be configured on the command line.  You could then run several instances of the fillet application with different parameters and output stream combinations (i.e., have a mobile stream group and a set top box stream group with some streams overlapping).  If you do run multiple instances using the same source content, you will want to receive the streams from a multicast source instead of unicast.

The HLS(TS) mode is robust and is running in some production environments today.  The fragmented MP4 output modes are not fully ready for production, but feel free to experiment and provide feedback.  The HLS(TS) output mode is very reliable and can handle stream discontinuities quite well.  I started developing this packager because there wasn't anything budget friendly available that would reliably work in a production environment.  A lot of people I work with don't have million dollar budgets.  I am also hoping to make this as simple as possible to setup, use and deploy.  I will work on statistics collection/reporting once I get closer to an official release.  

Finally, the HLS(TS) mode that is implemented in the fillet application writes out *separate* video and audio transport stream files and signals them in *separate* manifests.  I implemented the packaging of the audio and video in a file rotation so that the older files are replaced by newer files (this is so the drive doesn't fill up and doesn't have to rely on an outside script to purge old files).  The rollover point is controlled in the code and is set to 128 files.  One of the additional features of the fillet application is its resiliency to source stream discontinuities and/or signal interruptions.  I take advantage of the #EXT-X-DISCONTINUITY flag in the manifest to deal with these types of situations so that the player doesn't have to restart or get into a strange state.  I am also caching some of the context data in /var/tmp with a filename of hlsmux_state_#####, where ##### is the instance identity as you will see in the usage guidelines.  This is so that if you stop/restart the application, it will come back up right where it left off.  If you want to restart the sequence numbering, you can delete this state file in /var/tmp when the application is not running.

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

Features TODO List
------------------------------
HEVC repackaging<br>
Background mode (run as Linux service)<br>
REST API<br>
Apache/Nginx integration guide (this is just mostly documentation- include info on json web tokens (JWT))
Widevine integration<br>
AC3 audio (combo AC3 and AAC)<br>
WebVTT caption output<br>
TTML caption output<br>
Audio only mode<br>
WebDAV publishing<br>
Archiving mode<br>
Docker container deployment instructions<br>
Ad-insert<br>
Blackout<br>
Dynamic segment sizes<br>
Restart on reboot<br>
Stats collection/monitoring<br>
<br>
I could also really use some test content with SCTE35.  If anyone has any, please send me an email.<br>
<br>

Commercial Usage
----------------
The application is free to use for commercial and/or private deployments (subject to GPL license).

I do offer fee based consulting so please send me an email if you are interested in retaining me for any support issues or feature development.  I have several support models available and can provide more details upon request.  You can reach me at: cannonbeachgoonie@gmail.com

