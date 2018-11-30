Apache Setup
------------

Basic Apache Based Origin Server Installation on Ubuntu 16.04<br>
<br>
cannonbeach@insanitywave:$ sudo apt-get update<br>
cannonbeach@insanitywave:$ sudo apt-get upgrade<br>
cannonbeach@insanitywave:$ sudo apt-get install apache2<br>
<br>
Reading package lists... Done<br>
Building dependency tree<br>
Reading state information... Done<br>
The following NEW packages will be installed:<br>
apache2<br>
0 upgraded, 1 newly installed, 0 to remove and 10 not upgraded.<br>
Need to get 86.8 kB of archives.<br>
After this operation, 502 kB of additional disk space will be used.<br>
Get:1 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 apache2 amd64 2.4.18-2ubuntu3.8 [86.8 kB]<br>
Fetched 86.8 kB in 0s (376 kB/s)<br>
Selecting previously unselected package apache2.<br>
(Reading database ... 212629 files and directories currently installed.)<br>
Preparing to unpack .../apache2_2.4.18-2ubuntu3.8_amd64.deb ...<br>
Unpacking apache2 (2.4.18-2ubuntu3.8) ...<br>
Processing triggers for man-db (2.7.5-1) ...<br>
Processing triggers for ufw (0.35-0ubuntu2) ...<br>
Processing triggers for systemd (229-4ubuntu21.2) ...<br>
Processing triggers for ureadahead (0.100.0-19) ...<br>
Setting up apache2 (2.4.18-2ubuntu3.8) ...<br>
<br>
Apache will serve files from /var/www/html.  You can point a web browser to the system and it will load index.html which is contained in that directory.<br>
