## Pokemon Go 0.59.2 + Galaxy Note 4 + Fake GPS go 5.6

confirmed to work with the following combination

* Samsung Galaxy Note 4: SM-N910C, Android 6.0.1 
* Pokemon Go: 0.59.1, 0.59.2 (Android)
* Fake Gps Go: Version 5.6

```
Device name: Galaxy Note 4 (Exynos)   
Model: SM-N910C  
Region: XXV (Vietnam)   
(Release date): 12:16:24 2017-03-02  
PDA: N910CXXS2DQB3   
CSC: N910COLB2DPE3   
OS: Android   
Version: 6.0.1 
```

## How to

1. Flash Note 4 with N910CXXS2DQB3 + N910COLB2DPE3 ROM
2. Install Fake Gps Go (6.2) (from .apk, this app has been removed from Google Play)
3. Set Fake Gps Go as the "Mock location" App. Run it.
4. Install Pokemon Go (0.59.2)
5. Now it works

## Notes

1. The combinations above work
2. It should works for ROM without GPS security patches too 
3. Any ROM without the GPS fix (from Google) should work
4. It is not the app (Fake Gps Go) fault, you get "Failed to detect location" because of the GPS fix (from Google) has been applied by your mobile vendor on your phone
5. Samsung ROMs (6.0.1-ish) (probably applies for other vendors as well) prior to 2017/03/02 should work 
6. For Samsung Galaxy Note 4, from 2017/03/24, the following patch/update fixes the GPS bugs (therefore, GPS spoofing, for example with Fake Gps Go (6.2) stops working from this patch): "Galaxy Note 4 (Exynos)   SM-N910C  XXV   14:50:31  2017-03-24  N910CXXU2DQC2   N910COLB2DPE3   Android   6.0.1"
7. I think this method works for other Samsung models. Please make a try and share your successes. 
8. I think this method also works for another smartphone vendors such as LG, Sony. Please make a try and share your successes. 
9. As of 2017/04/01, Fake GPS Go has been deleted from Google Play. The author of the app says the app is safe and the reason why Fake GPS Go is removed from Google Play is that it exploits a security hole of the Android OS. Fake GPS Go is not open source, you need to trust the app, the author that the app is safe and ignore the warning ("harmful"). 
10. Alternatively, you can use old versions of Fake GPS go (instead of using latest .apk which is not on Google Play)
11. What I do here is with a non-rooted Android
12. Many virus scanners detect Fake GPS Go version 6.2 and 6.5 as malware/virus. The author says it is safe to use and that the reason why Fake GPS Go 6.2/6.5 is detected as a malware is "exploit" (making use) of Android bugs
13. You can use Fake GPS Go version 5.6 as well (works with Pokemon Go 0.59.2, Android 6.0.1). No malware alerts detected. 

## References
* ROM for Samsung * (in Vietnam): https://s-update.samsungvn.com/?model=SM-N910C
* ROM for Samsung devices: https://www.sammobile.com/firmwares/database/SM-N910C/XXV/
* Google fixes GPS bugs in their Android codebase (includes 7.1, 6.0.1): https://pokemongohub.net/android-7-1-security-update-disables-gps-spoofing-pokemon-go/
* Old versions of Fake GPS Go: https://apkpure.com/fake-gps-joystick/es.excellentapps.fakegpsgo
* Fake GPS Go FAQ: http://www.excelenteapps.com/fakegps/frequently-asked-questions-faq/
* Google: How to flash (Samsung) ROM with odin3
* Google: How to turn on Developer settings in Android (6.0-ish)
* Google: How to set Mock location on Android (6.0-ish)

## Licenses

This document is licensed under BY-SA – Attribution-ShareAlike. Feel free to share, fork.