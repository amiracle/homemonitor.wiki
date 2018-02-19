# Splunk running on Windows 10

- Install Splunk as Admin or with Administrator Privileges 
- Once installed, enable port 514 (UDP) in Splunk
    - Settings -> Data Inputs -> UDP -> Add New -> Port 514 sourcetype=syslog
- Run netstat -an and look for UDP 0.0.0.0:514 to show that Splunk is listening on port 514
- On Windows Host, make sure that the firewall is allowing UDP 514 traffic inbound
    - Control Panel -> System and Security -> Windows Defender Firewall -> Allow an app through Windows Firewall -> Advanced Settings -> Inbound Rules -> New Rule... -> Port (Next) -> UDP, Specific Port 514 (Next) -> Allow Connection (Next) -> Rule Applies Domain, Private and Public (Checked) (Next) -> Name it Syslog and Finish)

## Tested using netcat script to send test messages
Windows 10 Pro (Build 16299) / Windows 10 Home (Build 16299)
Hypervisor Oracle Virtual Box
Bridged Adapter (Directly Attached NIC)
syslog test script : [https://github.com/dbough/syslog-generator](syslog-generator)

### Results
Setup Splunk on Windows 10 Pro server and setup Splunk to listen on port UDP:514. 
Ran netstat -an and saw UDP 0.0.0.0:514 enabled. 
Sent test messages using script to Windows 10 Pro box.

#### [Youtube Video](https://youtu.be/fA4FYe3LqnQ)
