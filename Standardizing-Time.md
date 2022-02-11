# Reflection
* In this lab we were expected to create consistent time throughout the network. This is being done so that there is uniformity amongst the systems, so when logging, the format is consistent. Over the course of this lab, I did not experience any issues.
## Changing time format on rw01
* In `rsyslog.conf` comment out the line `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
* This will change the format to include the year, timezone, and offset information
* Restart the service
## Changing time format on web01
* Comment out the same line in `rsyslog.conf` as you did on rw01
* Restart the service
* To test, create a log using `logger -t test whattimeisit` then `cat /var/log/messages | grep whattimeisit`
## Changing the time format on log01
* Do the same exact thing as the other two machines
## Verify and check that graylog is getting the time update
* Graylog should do this automatically and you will be able to check by adding +5 to the current time EST