GPD P2 MAX Fan can be a bit loud out of the box. There's a way to control fan speed by writing to 0x31 register of EC. The values that need to be written are dependent on BIOS version and BIOS Fan policy. 

# BIOS version
This guide is for BIOS 0.24. If you have an older version - please upgrade before proceeding further.

Direct download: http://www.gpd.hk/filedownload/29484

Official GPD P2 Max BIOS and drivers page: https://www.gpd.hk/gpdp2maxfirmwaredriverbios

# BIOS Fan policy
Shutdown the laptop, hold Del and press Power. Switch to the second tab and set "Fan policy" to "Quiet mode". Press F4 (Fn + 4) to save the settings and reboot.

# Installing NoteBook FanControl (nbfc)
There are probably multiple ways to write to ACPI registers, but the easiest one is to install NoteBook FanControl (nbfc), which makes use of Ring0 driver to get access to EC. While being useful, nbfc is not well optimized and there are probably better alternatives. Anyway, this guide so far uses nbfc and if you have other suggestions - you're welcome.
You can download nbfc from here https://github.com/hirschmann/nbfc/releases

# Installing GPD P2 MAX fan control profile
* Download [GPD P2 MAX 0.24 BIOS Fan Policy Quiet Mode.xml](https://github.com/vadimpanin/GPD-P2-MAX-Fan-Control/raw/master/GPD%20P2%20MAX%200.24%20BIOS%20Fan%20Policy%20Quiet%20Mode.xml) (Right-click + Save As)
* Copy it to `C:\Program Files (x86)\NoteBook FanControl`
* Run NoteBook FanControl GUI application
* Select `GPD P2 MAX 0.24 BIOS Fan Policy Quiet Mode` profile from the drop-down list (if you don't see it there, make sure that you copied the file in the right folder)
* Enable fan control by choosing `Enable`
* (Optional) move Fan Speed slider and verify that fan speed (audible) changes accordingly, then switch back to the rightmost position (Auto)

# That's it
This profile has been tested on several devices. The highest temperatures you'll get will be always when the charger is attached.

The profile has 6 fan speeds, with the lowest one being 'fan off'.
* CPU 45C and under – fan:  off
* CPU triggered 50C -> 45C - fan: slowest (barely audible)
* CPU triggered 55C -> 50C – fan: slow (noticeable only in a quiet room)
* CPU triggered 60C -> 55C – fan: medium
* CPU triggered 65C -> 60C – fan: fast
* CPU triggered 70C -> 65C – fan: fastest
Fan speed is adjusted every 2 seconds.

# (Optional) Undervolting
It is recommended to undervolt your device using Intel XTU. It will allow P2 MAX to work longer while producing less heat. In general, P2 MAX seems to accept well undervolting to -0.085V.
You can also tune-up TDP in Intel XTU, because switching to Fan policy: Quiet mode automatically means lowering TDP from 8W to 6W, which leads to performance degradation. Just be sure to watch VRM temperatures while charging is you increase TDP back to 8W.

# Linux support
NBFC does support Linux, but it requires installing Mono which is a bit of an overkill. There are other approaches, for example this one https://github.com/casainho/GPD_P2_Max-Linux_tweaks/wiki