Depending on the hardware available your power distribution and consumption can be monitored and recorded within the log files created by APM:Copter

Where information is available the APM Log File Analyser will attempt to review this information and summaries it along with point out any issues found.

Also worth noting is that towards the top of the text based analysis are the fail safe settings for the flight being analysed, these are often important when reviewing power issues. For example, they may help you understand why RTL was automatically activated, or understand at what state the power system needs to be in to activate a FailSafe.

![FailSafe Settings](http://apmloganalyser.x10host.com/Documentation/FailSafe Settings.jpg)

If a Power FailSafe is activated then it will be recorded in the logs and detail in the text based analysis, for example:

![FailSafe Settings](http://apmloganalyser.x10host.com/Documentation/Battery Fail Safe - Text.jpg)

At the bottom of the text based analysis we can see a power summary.

![FailSafe Settings](http://apmloganalyser.x10host.com/Documentation/Power Summary.jpg)



Using the Power Analysis graph we can clearly see the fall of the Main Battery Voltage.

![FailSafe Settings](http://apmloganalyser.x10host.com/Documentation/Power Chart.jpg)