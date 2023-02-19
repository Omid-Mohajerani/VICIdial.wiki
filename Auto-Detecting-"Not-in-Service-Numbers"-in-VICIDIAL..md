Recently I noticed that my VICIdial is not detecting "Not in Service Numbers".

The sip trace to the provider shows that I'm getting "503 Service Unavailable" but in VICIdial it marks as ANSWERED. 

![](https://github.com/Omid-Mohajerani/VICIdial/blob/main/screenshots/VICIDIAL_NIS_01.png?raw=truehttps://github.com/Omid-Mohajerani/VICIdial/blob/main/screenshots/VICIDIAL_NIS_01.png?raw=true)

That's because VICIdial does not Log the calls with a "CONGESTION" response with the default configuration. In order to enable that we need to activate "Enhanced Disconnection Logging" in system settings. 

![](https://github.com/Omid-Mohajerani/VICIdial/blob/main/screenshots/VICIDIAL_NIS_02.png?raw=true)

And now VICIdial marks Not in Service Calls as "ADCT" or "Disconnected Number Temporary"

![](https://github.com/Omid-Mohajerani/VICIdial/blob/main/screenshots/VICIDIAL_NIS_03.png?raw=true)


