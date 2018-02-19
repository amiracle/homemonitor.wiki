# Splunk running on Windows 10

- Install Splunk as Admin or with Administrator Privileges 
- Once installed, enable port 514 (UDP) in Splunk
    - Settings -> Data Inputs -> UDP -> Add New -> Port 514 sourcetype=syslog
- Run netstat -an and look for UDP 0.0.0.0:514 to show that Splunk is listening on port 514
- On Windows Host, make sure that the firewall is allowing UDP 514 traffic inbound
    - Control Panel -> System and Security -> Windows Defender Firewall -> Allow an app through Windows Firewall -> Advanced Settings -> Inbound Rules -> New Rule... -> Port (Next) -> UDP, Specific Port 514 (Next) -> Allow Connection (Next) -> Rule Applies Domain, Private and Public (Checked) (Next) -> Name it Syslog and Finish)

## Tested using netcat script to send test messages

