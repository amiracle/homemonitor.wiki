# Setup home | monitor > app for Splunk

## Pre-request
First, make sure that your modem / router / firewall can send data out via syslog.  This is usually sent on port 514 via UDP. The best way to find out is google the model of the device you have and see if the support page shows that the device can send logs via syslog.  For example, the Asus RT-N66U can be configured to send data via syslog.  Additionally, popular open source firewalls (e.g. pfsense) can also send data via syslog.

## Setup Splunk, pick your OS

[Download Splunk](http://www.splunk.com/en_us/download/splunk-enterprise.html)

### Linux (RedHat, CentOS, Ubuntu, Debian etc.) / Mac OSX 

Once you've installed Splunk on your preferred Linux platform, you can either run Splunk as root or change the default syslog port from 514 to a port higher than 1024 in order for Splunk to listen to it as a non-root user.  Let's assume that you are going to run Splunk as root; doing so we need to enable your Splunk server to listen on UDP port 514.  This can be done via the webUI or the command prompt. 

By default, installing the home | monitor > app for Splunk will have the UDP 514 input enabled.  

### Windows 

Make sure to either disable the Windows Firewall or allow for traffic to come into your Splunk server on Windows via protocol UDP / port 514 .
When Enabling the bandwidth test on Windows, you will need to manually setup the inputs.conf page to enable it.  Your inputs.conf should look like this:

[udp://514]
disabled = 0

[script://$SPLUNK_HOME\etc\apps\homemonitor\bin\speedtest.bat]
disabled = 0

[Next Step: Configure Home Monitor](https://github.com/amiracle/homemonitor/wiki/Configure-home-monitor-app-for-Splunk)